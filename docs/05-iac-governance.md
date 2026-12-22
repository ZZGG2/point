# 5. IaC 품질과 운영 거버넌스

> **요약** — 5명이 3개 레포에서 각자 AI 코딩 도구를 쓰며 실제 클라우드를 다루는 환경이었습니다.
> "실수해도 바로 보이고, 위험한 일은 사람만 하게" 를 목표로 **리뷰 가시성(plan 코멘트) · 변경 감시(drift) · 운영 작업 규칙 · 결정 기록(ADR)** 을 만들었습니다.

---

## 5-1. Terraform plan 을 PR 코멘트로

**문제** — CI 가 원격 plan 까지 돌았지만 결과가 Actions 로그 안에만 있어, 리뷰어가 "이 PR 이 무엇을 바꾸는지" 를 보려면 로그를 열어야 했습니다.

**해결** — root 마다 plan 요약 코멘트를 하나 달고, 새 push 때 **같은 코멘트를 고칩니다** (코멘트가 쌓이지 않게). 코멘트 형식 (예시):

```diff
### ⚠️ `envs/aws-prod/20-data` — 1 추가 · 1 변경 · 1 교체 · 0 삭제
+ create aws_s3_bucket.logs
~ update aws_iam_role.ci
! replace aws_eks_access_entry.admin["arn:***"]
```

- **Public 레포라서** 속성 값은 쓰지 않고 리소스 주소·동작만 남기며, 주소에 섞일 수 있는 **계정 ID(12자리)·ARN 은 가립니다.**
- 삭제·교체가 있으면 ⚠️ 로 눈에 띄게, plan 실패·원격 plan 대상이 아닌 root(30-cluster 등)도 상태를 구분해 표시합니다.
- fork PR 은 토큰이 읽기 전용이라 건너뜁니다.

## 5-2. 주 1회 drift 감지

**문제** — 설계 문서에는 drift 감지가 있었지만 워크플로가 없었습니다. 콘솔·로컬 변경(팀 규칙상 금지)이 생겨도 알아챌 방법이 없었습니다.

**해결**

- 매주 월요일 09:00 KST(+ 수동 실행)에 apply 대상과 같은 root 를 `terraform plan -detailed-exitcode -lock=false` 로 확인 — 0 변경 없음 / 2 drift / 1 실패
- drift 나 실패가 있으면 `[drift]` 이슈를 열고, 이미 열려 있으면 **댓글로 이어 붙입니다** (중복 이슈 방지)
- 읽기 전용 plan 역할을 재사용해 **새 권한·새 시크릿 0개**, state 를 잠그지 않아 apply 와 겹쳐도 막지 않음
- CI 가 접근할 수 없는 30-cluster 는 제외하고 그 사실을 문서에 명시 ([2번 문서](02-terraform-redesign.md#2-2-ci-범위-설계--ci-가-못-하는-것-을-정직하게-나누기-116))

## 5-3. 실제 환경 운영 작업 등급

**계기** — AI 도구가 Grafana API 를 확인하려고 **관리자 비밀번호를 변수에 읽은 일**이 있었습니다. 출력하지는 않았지만, "어디까지가 허용인가" 가 사람·AI 마다 다르게 해석될 수 있다는 게 문제였습니다.

**결정** — 로컬에서 실제 환경에 하는 작업을 5등급으로 나눠 팀 규칙에 넣었습니다.

| 등급 | 예 | 누가 |
|---|---|---|
| ① 읽기 | `kubectl get/describe/logs`, 클라우드 `describe/list` — **Secret 값은 AI 가 읽지 않음** (출력하지 않고 변수에 담는 것도 금지) | 사람·AI |
| ② 상태 복구 | `rollout restart`, ArgoCD sync 시작·취소 — 원하는 상태(이미지·replicas)를 바꾸지 않는 것만 | 사람만 |
| ③ 데이터·권한 | DB 계정 스크립트, 시크릿 값 입력, 이미지 정리 — **사전 계획 댓글** 필수 | 사람만 |
| ④ 리소스 변경 | `kubectl apply/delete/patch`, 콘솔 변경 | 금지 (Git·CI 로만) |
| ⑤ Terraform 로컬 apply | CI 자격 증명 최초 부트스트랩, 30-cluster | 사람만, 이슈에 기록 |

- 규칙은 **단순하게** — "시크릿은 사람만" 처럼 해석의 여지를 줄였습니다.
- 모든 운영 작업은 KST 시각·등급·명령(시크릿 제외)·이유·결과를 이슈 댓글로 남깁니다. 실제 클러스터 재생성 때도 이 형식으로 기록했습니다.

![작업 서버 · egress 통제](images/05-ops-workstation-egress.drawio.svg)

<sub>실제 환경 작업은 작업 서버(ops-workstation)에서 합니다 — Session Manager 로만 접속하고, 외부로 나가는 통신은 DNS Firewall 허용 도메인과 443 으로 제한합니다.</sub>

## 5-4. 팀 공통 AI 규칙 운영

팀원 5명이 Claude Code·Cursor·Copilot 등 서로 다른 AI 도구를 쓰면서, **AI 마다 다른 판단으로 구조·결정이 충돌**하는 문제를 막기 위한 공통 규칙(`AGENTS.md`)을 운영했습니다.

- **Decision Lock** — ADR 로 확정된 결정(아키텍처, 노드 풀, CIDR 표 등)을 AI 가 대체 제안·구현하지 못하게 표로 고정. 바꾸려면 새 ADR 이 필요
- **작업 시작·종료 절차** — 시작 전 중복 이슈·같은 파일을 수정 중인 PR 확인, 이슈 없이 작업 금지, PR 본문에 변경 파일·리소스 목록 필수
- **버전 관리** — 원본 1개(`team/ai/AGENTS.common.md`)를 고치면 버전을 올리고 스크립트로 3개 레포에 동기화 PR. v1.5 → **v1.13** 까지 결정이 생길 때마다 반영
- **AI 사용 여부는 PR 마다 표시** — 커밋·PR 에 AI 서명 문구를 넣지 않고, PR 템플릿의 "AI 사용" 체크박스(사용 도구 포함)로만 남김

## 5-5. 결정을 기록하는 방식 (ADR)

- 주요 선택마다 **맥락 → 결정 → 고려한 대안(표) → 결과(+/−)** 형식의 ADR 을 쓰고, Proposed → 팀 승인 → Accepted 로 전환 (제가 쓴 ADR 10건)
- 결정이 바뀌면 기존 ADR 본문은 고치지 않고 **새 ADR + `Superseded by`** 로만 연결 — 왜 바뀌었는지 이력이 남음
- 설계 문서는 목표, 코드는 현재라 둘이 어긋나기 쉬워서, **"설계 ↔ 코드 ↔ 실제 배포" 현황 문서**를 따로 두고 주기적으로 대조·갱신

---

## 근거 (원본 PR)

| 구분 | 링크 |
|---|---|
| plan 코멘트 | [infra#225](https://github.com/JWDJM/point-infra/pull/225) · [infra#226](https://github.com/JWDJM/point-infra/pull/226) |
| drift 감지 | [infra#227](https://github.com/JWDJM/point-infra/pull/227) |
| 운영 작업 등급 | 논의 [infra#124](https://github.com/JWDJM/point-infra/issues/124) · 규칙 v1.10.0 [infra#149](https://github.com/JWDJM/point-infra/pull/149) · 재생성 작업 등급 v1.13.0 [infra#185](https://github.com/JWDJM/point-infra/pull/185) |
| AI 공통 규칙 | v1.11.0 [infra#162](https://github.com/JWDJM/point-infra/pull/162) · v1.12.0 [infra#175](https://github.com/JWDJM/point-infra/pull/175) · 리뷰 도구 [infra#3](https://github.com/JWDJM/point-infra/pull/3) |
| 현황 문서 | [infra#18](https://github.com/JWDJM/point-infra/pull/18) · [infra#138](https://github.com/JWDJM/point-infra/pull/138) · 전면 갱신 [infra#228](https://github.com/JWDJM/point-infra/pull/228) |
