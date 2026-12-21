# 7. 검증 — 부하 테스트와 DR 훈련

> **요약** — 설계 목표(이벤트 피크 20,000 RPS, RTO ≤ 30분, RPO ≤ 5초)를 문서가 아니라 **실제 prod 환경 측정**으로 확인했습니다.
> 부하 테스트는 **약 16,000~19,000 RPS** 까지 올려 병목을 RDS → GC → 확장 지연 순서로 찾아 고쳤고, 운영 기준을 **15,000 RPS** 로 정했습니다.
> DR 은 AWS 리전 장애를 실제로 주입(FIS)해 **RTO 18분 41초 · RPO 약 1초** 를 확인했고, Failback 을 자동화해 **40분+ → 5분 35초** 로 줄였습니다.

<sub>**역할 구분** — 부하 테스트는 팀장(msugr), DR 훈련은 팀원(sia9876)이 주도한 **팀 작업**입니다. 이 문서는 팀 결과를 정리하고, 그 안에서 제가 맡은 부분은 [7-3](#7-3-내가-맡은-부분)에 따로 적었습니다.</sub>

| 항목 | 목표 | 실측 | 판정 |
|---|---|---|---|
| 이벤트 피크 처리량 | 20,000 RPS | 약 16,000~19,000 RPS (Round 5), 운영 기준 15,000 RPS (Round 6) | 부분 달성 — 아래 한계 참고 |
| RTO | ≤ 30분 | **18분 41초** (FIS 리전 장애 전체 훈련, 2026-12-15) | 달성 |
| RPO | ≤ 5초 | **약 1초** (복제 지연 0.46~0.94초) | 달성 (부하 없는 조건) |
| Failback | — | **5분 35초**, 사용자 쓰기 중단 1분 49초 | 자동화로 단축 |

---

## 7-1. 부하 테스트 — 병목이 옮겨 가는 순서대로

k6 를 AWS 안 EC2 부하 발생기(c7i.4xlarge 2대)에서 실행해, 1,000 RPS 부터 단계적으로 올렸습니다. 회차마다 **"지금 무엇이 먼저 막히는가"** 를 찾아 하나씩 고치고 다음 회차로 넘어갔습니다.

| 회차 | 날짜 | 부하 | 발견 | 조치 |
|---|---|---|---|---|
| 1차 | 12-09 | 1,000 RPS (조회) | 오류 0건 (33만 건 모두 200), 그러나 **HPA 가 부하가 끝난 뒤에야 확장**. 선형 추정상 RDS(`db.t4g.medium`)가 약 7,000 RPS 에서 한계 | 사전 확장 필요성 확인 |
| 2차 | 12-10 | 약 2,000 RPS | 5xx 0.004%, p95 26ms, RDS CPU 28% | — |
| Round 2 | 12-11 | 5,000 RPS | point-query 2개 → 10개까지 **약 4분** — 이벤트 시작 순간에는 늦음 | 이벤트 전 KEDA Cron 사전 확장 |
| Round 4 | 12-13 | 약 6,800 RPS | **RDS CPU 70%**, `BEGIN READ ONLY` 1초+ 대기. point-query CPU 는 46% 로 여유 → 병목이 DB 로 이동 | RDS `db.m7g.2xlarge`, Performance Insights |
| Round 5 | 12-13 | **약 16,000~19,000 RPS** (목표 20,000 시나리오) | RDS CPU 25~32%, 커넥션 약 560 — DB 는 여유. 대신 순간 폭주 구간에 **p99 3.5초**: 메모리 512Mi 라 JVM 이 SerialGC 를 자동 선택 → GC 정지 최대 약 450ms → 커넥션 대기 약 1,400 | point-query 를 G1GC 로 고정 (이미지 재빌드 없이 env) |
| Round 6 | 12-14 | 15,000 RPS | G1GC 효과 확인 회차. 이벤트 시작 직후 point-query 28 → **40개**, 로그인 때 user-service 8 → 10개까지 확장 | 이 값으로 운영 상한 확정 |

### 결론으로 바꾼 것

- **운영 RDS 크기**: 실측으로 `db.m7g.xlarge` (15,000 RPS 예상 CPU 약 50%) — 2xlarge 는 과하고 t4g.medium 은 불가
- **확장 방식**: "매주 수요일 고정 cron" 을 없애고, 이벤트·테스트마다 **시각을 정한 임시 cron PR → 끝나면 되돌리는 PR** 로. point-query 도 HPA → KEDA 로 바꿔 사전 확장 가능하게
- **상한값**: point-query max 40 (× 커넥션 풀 10 = 400), user-service max 12, 노드 풀 CPU 64 — 모두 Round 6 실측 근거
- **테스트용 확장은 반드시 원복** — RDS·부하 발생기·임시 cron 을 각각 되돌리는 PR 로 비용을 원래대로

### 한계 (정직하게)

- **20,000 RPS 를 유지한 상태의 p95·에러율 최종값은 기록으로 남아 있지 않습니다.** 확인된 최고치는 약 16,000~19,000 RPS 이고, 운영 기준은 그보다 낮은 15,000 RPS 로 잡았습니다.
- 처리량 위주 측정이라, 당첨 5,000명 정확성(중복 지급 0)은 동시 제출 통합 테스트([6번 문서](06-security.md#6-3-정답을-확인하지-않던-퀴즈))로 따로 확인했습니다.

---

## 7-2. DR 훈련 — 리전 장애를 실제로 주입

### 방식

- **AWS FIS** 로 prod 서브넷 9개(public·app·data)의 출입을 60분 차단 = 서울 리전 장애 재현
- 승인 1회 뒤 `dr-failover` 워크플로가 GKE 생성 → ArgoCD 동기화 → Cloud SQL 승격 → DNS 깃발 전환 → 스모크 테스트까지 자동 진행
- 복구 범위는 설계대로 로그인·잔액·내역·포인트 사용, 이벤트는 503 점검 응답 (ADR-0004)

### 회차별 결과

| 날짜 | 훈련 | RTO | 발견한 빈틈 → 조치 |
|---|---|---|---|
| 12-10 | 실전 failover (장애 주입 없음) | 약 13분 (대기 시간 제외) | 시크릿 누락·스크립트 버그 → 수정 |
| 12-11 | FIS 리전 장애 전체 훈련 | 19분 20초 | DNS 전환 직후 GCP 로드밸런서 전파 전 스모크 실행 → `/api/health` 200 대기 추가 |
| 12-14 | Failover + **수동 Failback** 리허설 | 20분 50초 | 전파 중 사용자에게 502·404 약 6분 → DNS 전환 전 준비 대기, 점검 페이지 자동 표시(2분 5초). Failback 수동 40분+ |
| **12-15** | FIS → Failover → **자동 Failback** (2회) | **18분 41초** | FIS 뒤 작업 서버 SSM 미연결(2회 재현) → 5분 내 미전달이면 즉시 실패·재부팅 안내. 스모크를 허용 IP 안의 작업 서버에서 실행 |

### 최종 실측 (2026-12-15, 2회차)

| 구간 | 소요 |
|---|---|
| FIS 시작 → 마지막 복제 시점 | FIS 뒤 **13초까지 복제됨** → 원장 유실 없음 |
| dr-failover 실행 → 스모크 통과 | **18분 41초** (FIS 시작부터 19분 18초) |
| Failback 실행 → 정방향 복제 재구성 | **5분 35초** (12-14 수동 40분+) |
| ⤷ 사용자 쓰기 중단 | **1분 49초** |
| 보상 consumer | 깃발이 `aws` 로 바뀌는 즉시 자동 재개 — 수동 단계 없음 |

### 한계

- RPO 약 1초는 **쓰기 부하가 거의 없는 조건**의 값입니다. 조회 2,000 RPS 부하 중에도 복제 지연은 1초 안이었지만, 쓰기 부하 중 RPO 는 아직 검증하지 않았습니다.
- FIS 는 네트워크 차단이라 AWS 가 **영구 소실**되는 경우(Redis 당첨자 명단까지 소실)는 재현하지 못합니다 — 이 경우는 재진행·일괄 보상이라는 비즈니스 결정으로 남겼습니다.

---

## 7-3. 내가 맡은 부분

테스트를 직접 돌리지는 않았지만, 테스트가 의존하는 확장·DR 기반을 만들었습니다.

| 영역 | 내용 |
|---|---|
| 사전 확장 기반 | point-command·user-service 를 고정 레플리카에서 **KEDA Cron + CPU** 로 전환 — user-service 는 로그인이 이벤트보다 먼저 몰려 10분 앞서 확장, bcrypt 순간 부하에 맞춰 CPU 60%. (이후 테스트 결과로 고정 cron 은 임시 cron PR 방식으로 바뀜) |
| 기동 안정성 | 4개 서비스 startupProbe — 확장 직후 느린 기동 중인 파드를 liveness 가 죽이는 재시작 루프 방지 |
| GCP DR 배포 | gcp-dr External Secrets 연동(AWS 와 같은 Secret 이름), GCP standby Terraform CI (WIF, plan/apply SA 분리, apply SA 에 IAM 관리 권한 없음) |
| DR 기간 로그 보존 | Failback 뒤 GCS 로그를 S3 로 옮기는 워크플로 (sha256 대조), **Object Lock GOVERNANCE 365일** 아카이브, Athena 로 내려받지 않고 SQL 조회 (쿼리당 10GB 스캔 한도) |

---

## 근거 (원본 PR · 이슈)

| 구분 | 링크 |
|---|---|
| 부하 테스트 | 목표·1차 [infra#372](https://github.com/JWDJM/point-infra/issues/372) · 사전 확장 [infra#388](https://github.com/JWDJM/point-infra/issues/388) · RDS 확장 [infra#504](https://github.com/JWDJM/point-infra/pull/504) · G1GC [infra#518](https://github.com/JWDJM/point-infra/pull/518) · 운영 RDS 크기 [infra#515](https://github.com/JWDJM/point-infra/pull/515) · 상한 확정 [infra#555](https://github.com/JWDJM/point-infra/pull/555) · 원복 [infra#513](https://github.com/JWDJM/point-infra/pull/513) · [infra#552](https://github.com/JWDJM/point-infra/pull/552) |
| DR 훈련 | 훈련 기록 [infra#279](https://github.com/JWDJM/point-infra/issues/279) · 목표 [infra#280](https://github.com/JWDJM/point-infra/issues/280) · 최종 정리 [infra#556](https://github.com/JWDJM/point-infra/issues/556) · [DR 런북](https://github.com/JWDJM/point-infra/blob/main/docs/06-disaster-recovery/dr-runbook.md) · FIS 템플릿 [infra#443](https://github.com/JWDJM/point-infra/pull/443) |
| 내 기여 | KEDA [infra#312](https://github.com/JWDJM/point-infra/pull/312) · [infra#315](https://github.com/JWDJM/point-infra/pull/315) · startupProbe [infra#309](https://github.com/JWDJM/point-infra/pull/309) · gcp-dr ESO [infra#144](https://github.com/JWDJM/point-infra/pull/144) · GCP CI [infra#157](https://github.com/JWDJM/point-infra/pull/157) · 로그 아카이브 [infra#453](https://github.com/JWDJM/point-infra/pull/453) · [infra#454](https://github.com/JWDJM/point-infra/pull/454) · [infra#466](https://github.com/JWDJM/point-infra/pull/466) |
