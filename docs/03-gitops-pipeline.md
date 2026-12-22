# 3. GitOps 배포 파이프라인 — 이미지 승격, 배포 PR 자동화, 계정 ID 없는 Git

> **요약** — "main 머지 → dev 자동 배포 → 검증한 **같은 이미지**를 prod 로 승격" 하는 흐름을 만들었습니다.
> 배포는 사람이 이미지 태그를 고치는 대신 **봇이 올린 PR 을 머지하는 것**으로 승인하고,
> Public 레포에 **계정 ID 를 한 글자도 쓰지 않으면서** 실제 ECR 주소로 배포되게 했습니다.

![CI/CD 파이프라인](images/03-cicd-pipeline.drawio.svg)

<sub>팀 기반: GitHub OIDC 공급자·ECR push 역할, Terraform apply 워크플로, GCP Artifact Registry push 용 WIF 는 팀원이 구축했습니다. 이 문서는 그 위에서 제가 설계·구현한 부분입니다.</sub>

---

## 3-1. ArgoCD 부트스트랩과 App of Apps

- `modules/aws/argocd-bootstrap` — 30-cluster apply 한 번으로 **ArgoCD 설치 + root Application** 까지 만들고, 나머지(Karpenter·LBC·ESO·KEDA·앱)는 Git 이 채우게 했습니다. 클러스터를 새로 만들어도 사람이 `kubectl apply` 할 일이 없습니다.
- K8s 매니페스트를 `base` → `components/aws`(dev·prod 공통) → `overlays/{aws-dev, aws-prod, gcp-dr}` 로 나누고, Application 도 환경별로 분리했습니다.
- 동기화 순서는 sync-wave 로 관리합니다: ExternalSecret(-1) → db-migration Job(0) → Deployment·HPA(1) → HTTPRoute(2). 이 순서를 잡으며 겪은 문제는 [4번 문서](04-troubleshooting.md)에 정리했습니다.

![배포 파이프라인 상세](images/03-gitops-pipeline.drawio.svg)

<sub>아래 3-2 ~ 3-4 (계정 ID 주입 · bump PR · 이미지 승격)를 한 장으로 정리한 그림입니다.</sub>

## 3-2. 계정 ID 없이 실제 ECR 주소로 배포 (ADR-0027)

### 문제

overlay 의 이미지 주소가 `ACCOUNT_ID.dkr.ecr...` 자리표시자라 파드가 이미지를 받지 못했습니다. 레포가 Public 이고 팀 규칙이 **계정 ID 커밋을 금지**하므로 Git 에 실제 값을 쓸 수 없었습니다.

### 해결

- 앱 Application(`apps-aws-<env>`)을 **Terraform 이 만들면서**, apply 시점에 `aws_caller_identity` 로 읽은 ECR 주소를 `kustomize.images` 로 넣습니다. 태그(`newTag`)는 Git 값을 그대로 씁니다.
- 첫 구현에서 **`newTag` 가 지워지는 문제**가 생겨([4번 문서](04-troubleshooting.md#2-이미지-태그가-latest-로-바뀌는-문제)) 래퍼 overlay(`overlays/aws-<env>-ecr`)를 두고 자리표시자 이름만 바꾸는 방식으로 고쳤습니다.
- GCP DR(`apps-gcp-dr`)도 같은 방식으로 Artifact Registry 주소의 프로젝트 ID 를 넣습니다.

### 원칙으로 정리 (ADR-0027)

"Terraform 은 ArgoCD 설치까지만" 이라는 기존 ADR 과 실제 코드가 달라져서, **다음 Application 을 어디서 만들지 판단할 기준**을 ADR 로 만들었습니다. Terraform 이 Application 을 만드는 건 아래 세 조건을 **모두** 만족할 때만입니다.

1. Git 에 쓸 수 없는 클라우드 값(계정 ID·프로젝트 ID)이 필요하다
2. Terraform 은 **그 값만** 주입 칸에 넣고, 매니페스트 본문은 Git 에 둔다
3. 만드는 모듈 README 표에 이름·값·이유를 적는다

그리고 "Terraform 이 만드는 Application 이 클러스터당 3개를 넘으면 다시 검토" 라는 **재검토 조건**을 함께 적어 두었습니다.

## 3-3. 배포 PR 자동화 (bump PR)

- 앱 레포 CI 가 이미지를 push 한 뒤, **GitHub App(`point-infra-bot`)** 으로 point-infra 에 태그 변경 PR 을 자동으로 엽니다. **PR 머지 = 배포 승인**이고, 배포 이력이 Git 에 남습니다.
- 처음엔 `yq`·`kustomize edit` 로 태그를 바꿨는데, 주석 정렬·서식·자리표시자 `newName` 까지 다시 써서 **PR diff 에 관계없는 줄이 섞였습니다.** 그래서 `newTag` 줄만 바꾸는 작은 스크립트(`set-image-tag.py`)를 만들었습니다.
- 같은 앱·같은 환경의 이전 bump PR 은 새 PR 로 대체하고 닫습니다 — 머지 대기 PR 이 쌓이지 않게.
- ArgoCD Image Updater 도 검토했지만 쓰지 않았습니다: Git write-back 은 계정 ID 를 커밋하고, ArgoCD write-back 은 Terraform 주입과 충돌하며 **배포 이력·승인 단계가 Git 에 남지 않습니다.**

## 3-4. dev → prod 이미지 승격 (재빌드 없음)

| 단계 | 태그 | 대상 |
|---|---|---|
| main 머지 | `dev-sha-<커밋>` | dev overlay 에 bump PR |
| `promote` 워크플로 (수동) | 같은 digest 에 `prod-sha-<커밋>` 추가 | prod(+ gcp-dr) overlay 에 bump PR |

- ECR 저장소는 dev·prod 공용으로 두고 **태그로 환경을 구분**합니다. prod 에는 dev 에서 검증한 바로 그 바이너리가 갑니다.
- 승격은 **태그를 먼저 붙이고 PR 을 엽니다** — PR 머지 → ArgoCD 동기화 시점에 이미지가 반드시 있어야 하기 때문입니다.
- ECR 수명주기를 `prod-` 태그 20개 **우선 보존** + 전체 30개로 바꿔, dev 빌드가 많아도 prod 롤백용 이미지가 밀려 지워지지 않게 했습니다.
- prod 에는 Sync Window 로 **이벤트 시간대 배포를 막습니다.**

## 3-5. GCP DR 배포 준비

- gcp-dr overlay 에 External Secrets(`ClusterSecretStore gcp-sm`)를 연결해, AWS 와 **같은 Secret 이름**으로 앱이 뜨게 했습니다 (앱 매니페스트 수정 없이 클라우드만 바뀜).
- GCP standby 환경의 Terraform plan·apply 를 CI 에 추가했습니다 (Workload Identity Federation, plan/apply 서비스 계정 분리). 첫 실행에서 버킷 IAM 조회 403 이 나 최소 권한(`iam.securityReviewer`)을 추가했습니다.

## 결과

- 앱 5개 + web 이 **사람이 태그를 손대지 않고** dev → prod 까지 배포 (2026-12-02 첫 실전 승격 이후 계속 사용)
- 배포 이력 = Git 이력, 배포 승인 = PR 머지
- Public 레포에 계정 ID·프로젝트 ID **0건**

---

## 근거 (원본 PR · ADR)

| 구분 | 링크 |
|---|---|
| ADR | [ADR-0027](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0027-terraform-argocd-app-injection.md) — 제안 [infra#143](https://github.com/JWDJM/point-infra/pull/143) · 승인 [infra#145](https://github.com/JWDJM/point-infra/pull/145) |
| ArgoCD | 부트스트랩 [infra#94](https://github.com/JWDJM/point-infra/pull/94) · overlay·Application 분리 [infra#89](https://github.com/JWDJM/point-infra/pull/89) · web 매니페스트 [infra#92](https://github.com/JWDJM/point-infra/pull/92) |
| 주소 주입 | [infra#101](https://github.com/JWDJM/point-infra/pull/101) · newTag 수정 [infra#102](https://github.com/JWDJM/point-infra/pull/102) · GCP [infra#141](https://github.com/JWDJM/point-infra/pull/141) |
| bump PR | [infra#118](https://github.com/JWDJM/point-infra/pull/118) · [backend#45](https://github.com/JWDJM/point-backend/pull/45) · [frontend#34](https://github.com/JWDJM/point-frontend/pull/34) |
| 이미지 승격 | [infra#132](https://github.com/JWDJM/point-infra/pull/132) · [backend#47](https://github.com/JWDJM/point-backend/pull/47) · [frontend#38](https://github.com/JWDJM/point-frontend/pull/38) |
| GCP DR | ESO [infra#144](https://github.com/JWDJM/point-infra/pull/144) · Terraform CI [infra#157](https://github.com/JWDJM/point-infra/pull/157) · 권한 수정 [infra#165](https://github.com/JWDJM/point-infra/pull/165) |
