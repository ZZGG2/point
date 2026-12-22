# 2. Terraform 인프라 재설계 — 환경 × 계층 state, 노드 풀 분리

> **요약** — 하나의 state 에 VPC·DB·EKS 가 묶여 있던 Terraform 을 **dev/prod × 계층(network·data·cluster)** root 로 나눠,
> dev 에서 먼저 검증하고 비싼 EKS 만 안전하게 지웠다 다시 만들 수 있게 했습니다.
> 클러스터 안에서는 **컨트롤러와 앱의 노드를 분리**하고, dev 는 실제 사용량을 근거로 최소 사양으로 줄였습니다.

![Terraform 계층](images/02-terraform-layers.drawio.svg)

---

## 2-1. 환경 × 계층 state 분리 (ADR-0023)

### 문제

| 문제 | 영향 |
|---|---|
| AWS 환경이 `aws-main` 하나뿐 | 노드 풀·DB 파라미터·모듈 버전 변경을 **운영에 바로 적용**해야 함 |
| state 가 1개 | 비용 때문에 EKS 만 지우고 싶어도 VPC·RDS 와 묶여 `-target` 으로 골라 지워야 함 → **실수하면 DB 까지 삭제** |
| 운영 설정(Multi-AZ, 삭제 보호)과 학습용 설정이 변수 기본값으로 섞임 | 어떤 값이 운영 값인지 코드만 보고 알 수 없음 |
| AWS CIDR 이 `10.10.0.0/16` 하나 | dev VPC 를 같은 대역으로 만들면 GCP DR VPN·피어링에 붙일 수 없음 |

### 결정

- `envs/aws-{dev,prod}/{10-network, 20-data, 30-cluster}` — **환경마다 3개 root**, 리소스 코드는 `modules/aws/*` 한 벌을 공유
- 계층 번호 = apply 순서 = 의존 방향. **위 계층만 아래 계층의 output 을 읽고**(`terraform_remote_state`), 같은 환경끼리만 읽음 — GCP DR 은 AWS state 를 읽지 않음 (DR 독립성)
- 아래 계층의 output 은 **"계층의 공개 API"** 로 취급 — 이름을 바꾸면 위 계층이 깨지므로 신중히, 비밀값은 output 에 넣지 않음
- dev VPC 는 예약 대역 `10.11.0.0/16` — CIDR 표 자체를 Decision Lock 으로 고정
- ECR 은 `global/` 로 빼서 dev·prod 공용 — **dev 에서 검증한 같은 이미지**를 prod 에 배포하기 위해서 ([3번 문서](03-gitops-pipeline.md))

### 이전 작업

아직 첫 apply 전이라 **운영 리소스를 옮길 필요가 없는 시점**에 구조를 바꿨습니다. 모듈 단위(vpc, eks, rds …)는 그대로 두고 root 만 나눠, 모듈 주소가 바뀌지 않게(`moved {}` 불필요) 했습니다. 같은 시기에 함께 정리한 것:

- DB 모듈을 Aurora → **RDS for PostgreSQL 16 Multi-AZ** 로 교체 (논리 복제 파라미터·`force_ssl`·`pg_cron`·`max_slot_wal_keep_size`)
- EKS 모듈 v20 → **v21**, AWS provider·VPC 모듈 `~> 6.0`
- `terraform-plan` CI 를 환경 × 계층 root 단위로 확장 — **바뀐 root 만 plan**

### 결과

- **30-cluster 만 단독으로 destroy → apply** 가능 — 실제로 dev 클러스터를 지웠다 다시 만들어 **사람 손 없이 약 28분에 Healthy** 를 확인 ([4번 문서](04-troubleshooting.md))
- 변경은 dev → prod 순서로 검증 가능

---

## 2-2. CI 범위 설계 — "CI 가 못 하는 것" 을 정직하게 나누기 (#116)

환경을 나눈 뒤 Terraform CI 가 세 가지 이유로 실패했습니다.

1. 아직 만들지 않은 dev root 는 remote state 가 없어 plan 실패
2. 30-cluster 의 허용 CIDR 변수가 CI 에 없음
3. 30-cluster 의 `helm_release`(ArgoCD)는 plan 단계에서도 **EKS API 에 접속**하는데, EKS public 엔드포인트는 허용 IP 만 받고 **GitHub hosted runner 의 IP 는 고정되지 않음**

runner IP 를 열어 주는 대신 **범위를 나누는 쪽**을 팀 합의로 택했습니다.

| 대상 | 방식 |
|---|---|
| 운영 중인 환경만 (`vars.TF_ACTIVE_ENVS`) | CI 가 plan → 승인 → apply |
| `envs/aws-*/30-cluster` | CI 는 fmt·tflint·validate 까지, plan·apply 는 **승인된 사람이 로컬** — 팀 AI 규칙에 "사람만 하는 예외" 로 명시 |

쓰지 않게 된 CIDR 시크릿(2번)은 만들지 않았습니다 — 필요 없는 비밀을 늘리지 않기 위해서입니다.

---

## 2-3. 노드 풀 분리 (ADR-0022) → dev 최소 사양 (ADR-0028)

### 문제

노드 풀이 2개(앱+컨트롤러 공용 `core`, 이벤트용 `event`)뿐이라, **앱의 부하·OOM 이 Karpenter·CoreDNS 에 영향**을 줄 수 있었습니다. Karpenter 가 흔들리면 이벤트 시간대 노드 확장 자체가 늦어집니다.

### 결정

| 풀 | 방식 | 용량 | 올라가는 것 |
|---|---|---|---|
| system | EKS 관리형 노드그룹 | On-Demand | 컨트롤러만 (taint `CriticalAddonsOnly`) |
| general | Karpenter NodePool | On-Demand | 상시 서비스 (taint 없음 → 매니페스트 수정 없이 자연스럽게 배치) |
| event | Karpenter NodePool | **Spot 우선** | event-service |
| monitoring | Karpenter NodePool | On-Demand, 비었을 때만 회수 | 모니터링 스택 (EBS 가 AZ 에 묶여 옮기지 않음) |

- **system 만 관리형 노드그룹인 이유** — Karpenter 가 자기가 만든 노드에 뜨면, 그 노드가 회수될 때 Karpenter 도 같이 내려갑니다.
- **Spot 은 event 만** — 상시 서비스와 모니터링은 Spot 회수로 끊기면 안 됩니다. 장애 때 모니터링까지 죽으면 원인을 볼 수 없습니다.

![EKS 세부 아키텍처 (prod)](images/02-eks-architecture.drawio.svg)

<sub>prod 기준 노드 풀 4개와 각 풀에 올라가는 워크로드입니다. dev 는 system + general 만 둡니다 (아래 ADR-0028).</sub>

### dev 는 측정값으로 다시 판단 (ADR-0028)

dev 를 처음 올린 뒤 노드 6대가 **모두 CPU 10% 미만**이었습니다. 레플리카·requests 를 줄여도 5대였고, 남은 노드 중 event·monitoring 은 **풀이 나뉘어 있어서 생긴 노드**였습니다.

- dev 는 **system + general 2개 풀**만 두고 event·모니터링을 general 에 배치 (prod 는 ADR-0022 그대로)
- dev 는 매번 다시 만드는 비용(apply 약 20분 + 첫 sync 수동 조치)이 반복돼 **상시 운영**으로 전환
- 결과: dev 노드 **6대 → 4대**

---

## 근거 (원본 PR · ADR)

| 구분 | 링크 |
|---|---|
| ADR | [ADR-0022](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0022-eks-node-pool-split.md) · [ADR-0023](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0023-terraform-env-split.md) · [ADR-0028](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0028-dev-always-on-single-node-pool.md) |
| 환경 × 계층 | ADR [infra#50](https://github.com/JWDJM/point-infra/pull/50) · 재편 [infra#87](https://github.com/JWDJM/point-infra/pull/87) · main 반영 [infra#91](https://github.com/JWDJM/point-infra/pull/91) · plan CI [infra#90](https://github.com/JWDJM/point-infra/pull/90) |
| 모듈 정비 | RDS 교체 [infra#73](https://github.com/JWDJM/point-infra/pull/73) · EKS v21 [infra#86](https://github.com/JWDJM/point-infra/pull/86) |
| CI 범위 | [infra#117](https://github.com/JWDJM/point-infra/pull/117) |
| 노드 풀 | ADR [infra#48](https://github.com/JWDJM/point-infra/pull/48) · 구현 [infra#88](https://github.com/JWDJM/point-infra/pull/88) · dev 최소 사양 [infra#154](https://github.com/JWDJM/point-infra/pull/154) · ADR-0028 [infra#158](https://github.com/JWDJM/point-infra/pull/158) · [infra#159](https://github.com/JWDJM/point-infra/pull/159) |
