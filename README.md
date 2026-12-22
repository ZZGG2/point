# 금융 포인트 플랫폼 — 이벤트 폭주 대응 하이브리드 MSA + 멀티클라우드 DR

> 평소엔 조용하다가 **주 1~2회 퀴즈·출석 이벤트 때 트래픽이 수백 배 폭증**하는 금융 포인트 서비스를,
> AWS(EKS) 위에 **필요한 곳만 확장**하도록 설계하고, AWS 리전 장애 때는 **GCP 로 핵심 기능만 살리는** 인프라를 코드로 구축한 팀 프로젝트입니다.

| | |
|---|---|
| 기간 | 2026-11-13 ~ 2026-12-19 (5인 팀) |
| 내 기여 | 머지된 PR **191개** (infra 134 · backend 32 · frontend 25, 2026-12-21 기준), 아키텍처 결정 기록(ADR) **28건 중 10건** 작성 |
| 원본 레포 | [point-infra](https://github.com/JWDJM/point-infra) · [point-backend](https://github.com/JWDJM/point-backend) · [point-frontend](https://github.com/JWDJM/point-frontend) |

> **📌 시간이 없다면 이 두 문서부터**
> 1. [아키텍처 전환 — Kafka 제거와 서비스 분리](docs/01-architecture-transition.md) — 대안을 비교해 구성요소를 줄이고, 무중단으로 서비스를 나눈 **설계 판단**
> 2. [트러블슈팅 기록](docs/04-troubleshooting.md) — 실제 클러스터에서 만난 문제 8건과 **사람 손 없이 28분 재생성**까지의 과정
>
> 설계 목표를 실측으로 확인한 결과는 [7. 검증 — 부하 테스트와 DR 훈련](docs/07-validation.md) 에 있습니다.

---

## 1. 무엇을 풀어야 했나

| 요구사항 | 목표 | 실측 ([7번 문서](docs/07-validation.md)) |
|---|---|---|
| 이벤트 피크 | **20,000 RPS**, p95 < 500ms, 에러율 < 0.1% — 선착순 5,000명 당첨 | 약 16,000~19,000 RPS 까지 확인, 운영 기준 **15,000 RPS** 로 확정 |
| 평시 비용 | 이벤트가 없을 때 이벤트용 노드 0~1대 | — |
| 리전 장애 | **RTO ≤ 30분, RPO ≤ 5초** — 포인트는 금전 가치라 원장 유실 불가 | 리전 장애 주입 훈련 **RTO 18분 41초 · RPO 약 1초** |
| 운영 방식 | 인프라 100% Terraform, 배포 100% GitOps, 주요 선택마다 ADR | — |

"전부 MSA" 나 "피크에 맞춘 상시 증설" 대신, **폭주하는 이벤트 도메인만 분리·자동 확장**하고 DR 도 **이벤트는 닫고 포인트·회원만 복구**하는 선택적 설계를 택했습니다.

## 2. 아키텍처

![아키텍처](docs/images/00-overall-architecture.drawio.svg)

<sub>draw.io 로 편집 가능한 SVG 입니다 (`docs/images/00-overall-architecture.drawio.svg` 를 draw.io 에서 열기).</sub>

- **이벤트 판정**: event-service 가 Redis(Valkey) **Lua 스크립트 한 번**으로 마감·중복·정답·재고 차감·보상 기록을 원자 처리 → DB 락 없이 선착순 판정
- **원장 반영**: 판정 결과를 Redis **Stream** 에 남기고 point-command 가 consumer group 으로 읽어 **멱등키**로 원장에 반영 (비동기)
- **서비스 4개**: user-service(JWT 발급) · point-command(원장 쓰기) · point-query(조회) · event-service, 서비스별 DB 계정 (원장은 INSERT 만)
- **DR (Pilot Light)**: RDS → Cloud SQL **PostgreSQL 논리 복제**를 상시 유지, 장애 때만 GKE 를 Terraform 으로 만들어 이벤트를 뺀 3개 서비스 복구

## 3. 내 역할

아키텍처 결정과 **AWS 인프라·GitOps·CI/CD 를 주도**하고, 그에 맞춰 백엔드 구조를 바꿨습니다.

- **아키텍처 결정** — Kafka·Debezium 제거, 서비스 분리, Terraform 환경 분리, 노드 풀 분리 등 ADR 10건 작성·승인
- **AWS 인프라** — Terraform 을 dev/prod × 계층(network·data·cluster) state 로 재설계, EKS·RDS·Karpenter·ArgoCD 부트스트랩
- **배포 파이프라인** — ArgoCD 부트스트랩, dev 에서 검증한 같은 이미지를 prod 로 승격, 배포 PR 자동화, 계정 ID 없는 이미지 주소 주입
- **운영 품질** — Terraform plan PR 코멘트·drift 감지, 클러스터 재생성 자동화, 운영 작업 등급 규칙
- **백엔드** — 서비스 분리 구현, 보안 취약점(CVE)·인증 공백 수정

## 4. 대표 성과

| | 성과 | 사례 |
|---|---|---|
| 🧩 | **Kafka·Debezium 을 걷어내고** Redis Stream·PostgreSQL 논리 복제로 단순화 → MSK·MSK Connect·Debezium 3개 제거, 판정과 보상 기록을 한 스크립트로 묶어 "당첨됐는데 기록 없음" 상태 제거 | [아키텍처 전환](docs/01-architecture-transition.md) |
| 🏗️ | Terraform 을 **환경 × 계층 state** 로 나눠 dev 변경이 prod 에 닿지 않게, apply 영향 범위를 계층 단위로 축소 | [Terraform 재설계](docs/02-terraform-redesign.md) |
| 🚀 | dev 에서 검증한 **같은 이미지(digest)를 재빌드 없이** prod 로 승격, 배포 승인 = 봇이 올린 PR 머지, Public 레포에 **계정 ID 0건** | [GitOps 파이프라인](docs/03-gitops-pipeline.md) |
| 🔧 | ArgoCD 동기화 순서 문제 4건을 고쳐 **클러스터를 지웠다 다시 만들어도 사람 손 없이 약 28분에 Healthy** | [트러블슈팅](docs/04-troubleshooting.md) |
| 🛡️ | 매 PR 에 Terraform plan 요약 코멘트, **주 1회 drift 자동 감지**, 실제 환경 작업을 5등급으로 나눈 운영 규칙 | [IaC 품질·거버넌스](docs/05-iac-governance.md) |
| 🔒 | 이미지 **CRITICAL CVE 0**, 운영 API 인증 공백·퀴즈 정답 미검증·약한 비밀번호 정책 수정 | [보안 개선](docs/06-security.md) |
| 📊 | (팀) prod 부하 테스트로 병목을 RDS → GC → 확장 지연 순으로 찾아 운영 기준 15,000 RPS 확정, AWS 리전 장애 주입 훈련 **RTO 18분 41초 · Failback 40분+ → 5분 35초**. 나는 KEDA 사전 확장·GCP DR 배포·DR 로그 보존 담당 | [검증](docs/07-validation.md) |

## 5. 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 클라우드 | AWS (EKS, RDS PostgreSQL 16, ElastiCache Valkey, ALB, Route 53, WAF, ECR, Secrets Manager) · GCP (GKE, Cloud SQL, Artifact Registry, Secret Manager) |
| IaC · GitOps | Terraform (S3 state, 환경 × 계층 root), ArgoCD (App of Apps), Kustomize (base · component · overlay) |
| Kubernetes | Karpenter (노드 풀 4개), KEDA (Cron 사전 확장), HPA, Gateway API (AWS LBC), External Secrets Operator, Pod Identity |
| CI/CD | GitHub Actions (OIDC · WIF), Trivy, CodeRabbit |
| 관측성 | Prometheus · Grafana · Alertmanager (kube-prometheus-stack), Loki(S3) · Alloy, CloudWatch |
| 애플리케이션 | Java 21 · Spring Boot 4.1, Redis Lua · Stream, Flyway, Testcontainers · ArchUnit / React 18 · TypeScript |

## 6. 사례 문서

1. [아키텍처 전환 — Kafka 제거와 서비스 분리](docs/01-architecture-transition.md)
2. [Terraform 인프라 재설계 — 환경 × 계층 state, 노드 풀](docs/02-terraform-redesign.md)
3. [GitOps 배포 파이프라인 — 이미지 승격, 배포 PR 자동화, 계정 ID 없는 Git](docs/03-gitops-pipeline.md)
4. [트러블슈팅 기록](docs/04-troubleshooting.md)
5. [IaC 품질과 운영 거버넌스](docs/05-iac-governance.md)
6. [보안 개선](docs/06-security.md)
7. [검증 — 부하 테스트와 DR 훈련](docs/07-validation.md) (팀 진행, 내 기여 구분)
