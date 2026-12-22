# 1. 아키텍처 전환 — Kafka 제거와 서비스 분리

> **요약** — 운영 부담이 큰 Kafka(MSK)·Debezium 을 걷어내고, 이미 쓰던 Redis 와 PostgreSQL 의 기본 기능으로 같은 요구사항을 만족시켰습니다.
> 그 위에서 회원·포인트가 한 덩어리였던 core-service 를 **돈이 움직이는 경로(쓰기)와 조회를 분리**한 3개 서비스로 나눴습니다.
> 두 결정 모두 ADR 로 대안을 비교해 팀 승인을 받은 뒤 구현까지 직접 진행했습니다.

![Before / After](images/01-before-after.drawio.svg)

---

## 1-1. Kafka·Debezium 제거 (ADR-0019 · ADR-0020)

### 문제

인프라에서 MSK 를 빼기로 하면서, Kafka 가 맡던 두 역할을 대신할 방법이 필요했습니다.

| Kafka 가 하던 일 | 요구사항 |
|---|---|
| **이벤트 → 원장 반영 통로** | 이벤트 폭주가 DB 로 바로 전파되지 않게 버퍼 역할, 실패 건 재처리·DLQ |
| **AWS → GCP 복제 통로** (Debezium → MSK → JDBC Sink) | 핵심 테이블 비동기 복제, **RPO ≤ 5초**, DR 경로가 AWS 에 의존하지 않을 것 |

그리고 기존 구조에는 원래부터 틈이 있었습니다.

- 판정(Redis Lua)과 발행(Kafka)이 **분리**돼 있어, 판정 직후 파드가 죽으면 **"Redis 에는 당첨, 메시지는 없음"** 인 상태가 생길 수 있었습니다. 이를 막으려고 발행 실패 시 당첨을 되돌리는 `rollback_reward.lua` 와 최대 3초 동기 대기가 있었습니다.
- JDBC Sink 가 테이블별 토픽을 병렬로 소비해, DR 쪽에서 **원장과 지갑이 서로 다른 시점**에 멈출 수 있었습니다 (그래서 보정 SQL 이 따로 필요했습니다).

### 대안 비교 — 원장 반영 통로

| 대안 | 판단 |
|---|---|
| **A. Redis Stream + consumer group** | 이미 쓰는 ElastiCache 로 해결, **판정과 기록을 Lua 한 번에 원자 처리** 가능, 기존 멱등 로직 재사용 → **채택** |
| B. event-service 가 DB 에 직접 쓰기 | 가장 단순하지만 서비스 간 DB 공유, 피크 때 파드 수 × 커넥션 풀로 RDS 커넥션 고갈 → 로그인·결제까지 영향 |
| C. SQS 등 클라우드 큐 | 관리형이지만 GCP 로 옮길 수 없고, 판정과 원자적으로 묶을 수 없음 |
| D. Kafka 유지 | 인프라 제거 결정과 충돌 |

### 대안 비교 — DR 복제 통로

| 대안 | 판단 |
|---|---|
| **A. PostgreSQL 네이티브 논리 복제** (PUBLICATION → SUBSCRIPTION) | 추가 구성요소 0, **트랜잭션 단위 적용**(원장·지갑이 같은 경계에서 끊김), Failback 역방향도 같은 기능 → **채택** |
| B. pglogical 확장 | 양쪽 확장 설치·버전 관리 부담 → Cloud SQL 이 네이티브 구독을 지원하지 않을 때의 예비안 |
| C. GCP Database Migration Service | 마이그레이션 목적 도구라 장기 운영 유연성 부족 |

예전 ADR 이 논리 복제를 **"관측성이 약하다"** 는 이유로 기각했었기 때문에, 그 사유에 하나씩 답을 붙였습니다.

| 걱정 | 대책 |
|---|---|
| 복제 지연을 볼 수 없다 | `pg_stat_replication`·`pg_replication_slots`, CloudWatch `OldestReplicationSlotLag` |
| RPO 근거(heartbeat)가 사라진다 | RDS `pg_cron` 이 heartbeat 테이블을 주기적으로 갱신 → Cloud SQL 에서 `now() - ts` 로 지연 측정 |
| 구독자가 끊기면 원천 디스크가 찬다 | `max_slot_wal_keep_size` 로 상한 + 디스크 알람 (원천 보호 우선) |

### 결정과 구현

```
event-service ──Lua 1회 (원자)──▶ Redis
                                  ├ 판정: 마감 · 중복(SADD) · 정답 · 재고(DECR)
                                  └ 당첨이면 같은 스크립트에서 XADD event:{id}:rewards
point-command ──XREADGROUP (consumer group, 자기 속도로 pull)──▶ 원장 INSERT (멱등키 UNIQUE) ──▶ XACK
```

- 처리 못 한 항목은 `XAUTOCLAIM` 으로 다른 파드가 가져가고, 전달 횟수 한도를 넘으면 DLQ Stream 으로 보냅니다.
- `XACK` 한 항목도 7일 보존합니다 — DR 후 되돌아올 때(Failback) **consumer group 위치를 되감아** 다시 지급할 근거로 씁니다.

### 결과

- **MSK · MSK Connect · Debezium 3개 구성요소 제거**, `rollback_reward.lua` 와 3초 동기 대기 삭제
- "당첨됐는데 기록 없음" 이 **구조적으로 불가능**해짐 (판정과 기록이 한 스크립트)
- 받아들인 비용: 내구성이 디스크(Kafka) → 메모리(ElastiCache, 비동기 복제)로 낮아짐 → **Multi-AZ 자동 장애 조치를 필수 조건**으로 명시하고, 필요하면 `WAIT` 로 복제본 반영을 기다리는 선택지를 남김
- 네트워크 방향이 반대로 바뀜 (GCP → RDS 5432). DR 경로 독립성은 유지 — 장애 때 구독을 끊을 뿐 AWS 를 참조하지 않음

---

## 1-2. core-service 를 3개 서비스로 분리 (ADR-0024)

### 문제

| 목표 | 이유 |
|---|---|
| 돈이 움직이는 경로를 조회 부하에서 격리 | 잔액·내역 조회는 가장 잦은 요청, 사용·적립은 드물지만 실패하면 금전 영향 |
| 조회만 독립 확장 | 조회가 몰려도 core-service 전체를 늘려야 했음 |
| 인증과 포인트 독립 배포 | 포인트 배포 실패가 로그인에 영향을 주지 않게 |

분리 전에 코드를 확인해 보니 도메인 간 코드 참조·스키마 간 FK·도메인을 넘는 트랜잭션이 **모두 0건**이어서, 지금이 분리 비용이 가장 낮은 시점이라고 판단했습니다.

### 결정

| 서비스 | 담당 | DB 권한 |
|---|---|---|
| user-service | 가입·로그인, **JWT 발급 주체**, JWKS | `users` 읽기·쓰기 |
| point-command | 포인트 사용 + 적립(Stream consumer) — **원장에 쓰는 유일한 서비스** | `point` 읽기·쓰기 (원장은 INSERT 만) |
| point-query | 잔액·내역·집계 | `point` **SELECT 만** |

설계하면서 특히 신경 쓴 원칙입니다.

1. **원장 쓰기는 한 서비스에서만** — 지갑 행 잠금·멱등키·음수 잔액 차단이 한 곳에서만 동작해야 잔액이 꼬이지 않습니다. append-only 는 앱 코드가 아니라 **DB 권한**(원장 UPDATE·DELETE 권한 없음)으로 강제했습니다.
2. **조회는 Read Replica 가 아닌 Primary 를 읽기 전용 계정으로** — 사용 직후 잔액에 바로 반영돼야 합니다 (read-your-writes).
3. **DB 인스턴스는 나누지 않고 계정만 나눔** — DR 논리 복제 경로(1-1)를 그대로 유지하기 위해서입니다.
4. **마이그레이션은 서비스가 아니라 `db-migration` Job 하나가** — 기존 마이그레이션 파일이 여러 스키마를 한 파일에 갖고 있어 수정 없이 나눌 수 없었습니다. ArgoCD Sync hook 으로 배포 전에 한 번 실행하고, 서비스 계정에는 DDL 권한을 주지 않았습니다.
5. **라우팅은 경로(PathPrefix)로만** — `/api/points/use` → point-command, 나머지 `/api/points/**` → point-query. HTTP 메서드로 나누는 방법도 있었지만 **GKE Gateway 가 HTTPRoute 메서드 매칭을 지원하지 않아** DR(GCP)에서 라우팅이 깨지는 것을 확인하고 경로 방식으로 정했습니다.
6. **서비스 간 동기 호출 0개** — 사용자 식별은 JWT `sub`, 비동기는 Redis Stream + 멱등키. 각 서비스는 공개키로 JWT 를 스스로 검증합니다.

![MSA 트래픽 흐름](images/01-msa-traffic.drawio.svg)

<sub>경로 기반 라우팅으로 서비스에 나뉘고, 서비스 간 동기 호출 없이 Redis Stream(①→②→③)으로만 이어집니다.</sub>

### 구현 순서 (무중단 전환)

API 경로를 바꾸지 않고 **Expand → Migrate → Contract** 로 옮겼습니다.

1. 공통 코드를 라이브러리 모듈로 추출, Flyway 를 `db-migration` 모듈로 분리, 서비스별 DB 권한 부여
2. point-query 신설 → HTTPRoute 로 조회 경로만 전환
3. point-command 신설 → 사용 경로 전환, 적립 consumer 를 point-command 로 일원화 (core-service consumer 중지)
4. 남은 core-service 를 user-service 로 정리, 옛 운영 API·퇴역 계정 권한 회수

### 결과

- 서비스 1개 → 3개 (+ event-service), **원장 쓰기 주체 1곳**·조회 계정 SELECT 만 — 권한으로 강제
- 프론트·OpenAPI 의 업무 API 경로 변경 **0건** (경로 기반 라우팅으로 뒤에서 교체)
- 받아들인 비용: `point` 스키마를 두 서비스가 공유 → 스키마 변경은 하위 호환(Expand → Migrate → Contract)으로만 하도록 규칙화

---

## 근거 (원본 PR · ADR)

| 구분 | 링크 |
|---|---|
| ADR | [ADR-0019](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0019-redis-stream-ledger-sync.md) · [ADR-0020](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0020-postgresql-logical-replication.md) · [ADR-0024](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0024-full-msa-split.md) |
| Kafka 제거 | ADR [infra#32](https://github.com/JWDJM/point-infra/pull/32) · 승인 반영 [infra#34](https://github.com/JWDJM/point-infra/pull/34) · Redis Stream 전환 [backend#9](https://github.com/JWDJM/point-backend/pull/9) · K8s 설정 [infra#40](https://github.com/JWDJM/point-infra/pull/40) |
| 서비스 분리 — 기반 | 공통 모듈 [backend#24](https://github.com/JWDJM/point-backend/pull/24) · db-migration 분리 [backend#25](https://github.com/JWDJM/point-backend/pull/25) · 서비스별 권한 [backend#27](https://github.com/JWDJM/point-backend/pull/27) · Sync hook Job [infra#63](https://github.com/JWDJM/point-infra/pull/63) · DB 계정 [infra#65](https://github.com/JWDJM/point-infra/pull/65) |
| 서비스 분리 — 전환 | point-query [backend#28](https://github.com/JWDJM/point-backend/pull/28) · [infra#66](https://github.com/JWDJM/point-infra/pull/66) / point-command [backend#29](https://github.com/JWDJM/point-backend/pull/29) · [infra#67](https://github.com/JWDJM/point-infra/pull/67) · consumer 일원화 [infra#68](https://github.com/JWDJM/point-infra/pull/68) / user-service 정리 [backend#31](https://github.com/JWDJM/point-backend/pull/31) · [infra#70](https://github.com/JWDJM/point-infra/pull/70) / 프론트 [frontend#22](https://github.com/JWDJM/point-frontend/pull/22) |
