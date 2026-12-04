# 4. 트러블슈팅 기록

> **요약** — 실제 클러스터를 올리며 만난 문제를 **증상 → 원인 → 해결 → 배운 점** 으로 남겼습니다.
> 대부분 "처음 한 번만 터지는" 순서·권한 문제였고, 하나씩 고쳐 **클러스터를 지웠다 다시 만들어도 사람 손 없이 약 28분에 Healthy** 가 되는 상태까지 만들었습니다.

| # | 문제 | 분류 |
|---|---|---|
| 1 | [GatewayClass 와 LB Controller 가 서로를 기다림](#1-gatewayclass-와-lb-controller-가-서로를-기다림) | ArgoCD 순서 |
| 2 | [이미지 태그가 latest 로 바뀌는 문제](#2-이미지-태그가-latest-로-바뀌는-문제) | GitOps |
| 3 | [HPA 가 대상 Deployment 보다 먼저 생성](#3-hpa-가-대상-deployment-보다-먼저-생성) | ArgoCD 순서 |
| 4 | [새 클러스터 첫 sync 에 사람 손이 필요](#4-새-클러스터-첫-sync-에-사람-손이-필요) | ArgoCD 순서 |
| 5 | [Gateway 가 설정 리소스보다 먼저 생성](#5-gateway-가-설정-리소스보다-먼저-생성) | ArgoCD 순서 |
| 6 | [다른 사람이 apply 하면 EKS 관리자 권한이 사라짐](#6-다른-사람이-apply-하면-eks-관리자-권한이-사라짐) | Terraform · IAM |
| 7 | [GCP Terraform CI 의 403](#7-gcp-terraform-ci-의-403) | 최소 권한 |
| 8 | [plan 코멘트가 jq 에서 실패](#8-plan-코멘트가-jq-에서-실패) | CI |
| ✅ | [검증: 클러스터 재생성 28분](#검증-클러스터-재생성-28분) | |

---

### 1. GatewayClass 와 LB Controller 가 서로를 기다림

| | |
|---|---|
| 증상 | `aws-load-balancer-controller` Application 이 `waiting for healthy state of GatewayClass/aws-alb` 에서 멈춤, LBC Deployment 는 생성조차 안 됨 |
| 원인 | GatewayClass 가 LBC 차트보다 **앞 wave** 에 있었는데, GatewayClass 는 **LBC 가 떠야** Accepted 가 됨 → 서로를 기다리는 교착 |
| 해결 | CRD·검증 정책만 wave -1 로 남기고 GatewayClass 를 wave 1 로: CRD(-1) → LBC 차트(0) → GatewayClass(1) |
| 배운 점 | sync-wave 는 "만드는 순서" 이면서 **"Healthy 를 기다리는 순서"** 다. 컨트롤러가 있어야 Healthy 가 되는 리소스는 컨트롤러 뒤에 둬야 한다 |

### 2. 이미지 태그가 latest 로 바뀌는 문제

| | |
|---|---|
| 증상 | ECR 주소 주입([3번 문서](03-gitops-pipeline.md#3-2-계정-id-없이-실제-ecr-주소로-배포-adr-0027)) 적용 후 이미지 주소는 맞는데 **태그가 `0.1.0` → `latest`** 로 바뀜. 그대로면 CI 가 태그를 커밋해도 prod 에는 latest 만 배포됨 |
| 원인 | ArgoCD 가 overlay 에서 `kustomize edit set image <이름>=<주소>` 를 실행하면서 **같은 이름 항목의 `newTag` 를 지움** |
| 해결 | 래퍼 overlay(`aws-<env>-ecr`)를 두고, 주입 대상을 서비스 이름이 아니라 **자리표시자 주소(`ACCOUNT_ID.../서비스`)** 로 바꿈 → 이름만 치환되고 태그는 유지. plan 은 `1 to change, 0 to destroy` (in-place) |
| 배운 점 | 도구가 "무엇을 덮어쓰는지" 를 렌더링 결과(`kubectl kustomize`)로 먼저 확인한다 |

### 3. HPA 가 대상 Deployment 보다 먼저 생성

| | |
|---|---|
| 증상 | prod 첫 배포에서 `HorizontalPodAutoscaler point-query ... deployments.apps "point-query" not found`, retry 반복 |
| 원인 | HPA 는 wave 0, 대상 Deployment 는 wave 1. ArgoCD 가 wave 0 실패로 판단해 **wave 1 로 넘어가지 않음** |
| 해결 | HPA 를 Deployment 와 같은 wave 1 로 |
| 배운 점 | "참조하는 쪽" 은 "참조되는 쪽" 과 같거나 뒤 wave 에 |

### 4. 새 클러스터 첫 sync 에 사람 손이 필요

| | |
|---|---|
| 증상 | 새 클러스터에서 db-migration Job·event-service ScaledObject 가 **Secret 없이** 떠서 멈춤 → 사람이 Job 을 지우고 재시작해야 했음 |
| 원인 | ExternalSecret 과 그 Secret 을 쓰는 리소스가 같은(또는 늦은) wave |
| 해결 | 모든 ExternalSecret 을 wave -1 로. ArgoCD 의 ExternalSecret health check 는 `Ready=True` 일 때만 Healthy 라 **Secret 이 실제로 생긴 뒤** 다음 wave 가 시작됨. ESO 가 아직 준비 안 됐으면 wave -1 이 실패하고 Application retry 가 다시 시도 |
| 배운 점 | 사람이 풀던 실패를 **"자동 retry 로 풀리는 실패"** 로 바꾸는 것이 목표. Application 간 순서는 두지 않고(Terraform 이 만드는 Application 은 root 의 wave 로 묶을 수 없음) 리소스 wave 와 retry 로 해결 |

### 5. Gateway 가 설정 리소스보다 먼저 생성

| | |
|---|---|
| 증상 | 클러스터 재생성 첫 sync 에서 Gateway 가 `LoadBalancerConfiguration "point-alb" not found` 로 거부됨 |
| 원인 | 둘 다 wave 0 이고 CRD 리소스라 ArgoCD 가 **kind 이름 순**(Gateway → LoadBalancerConfiguration)으로 적용 |
| 해결 | LoadBalancerConfiguration 을 wave -1 로 |
| 배운 점 | 같은 wave 안의 순서는 보장되지 않는다고 본다 — 의존 관계가 있으면 wave 를 나눈다 |

### 6. 다른 사람이 apply 하면 EKS 관리자 권한이 사라짐

| | |
|---|---|
| 증상 | 팀원이 30-cluster 를 로컬 apply 하려다 EKS API 권한이 없어 실패 |
| 원인 | EKS 모듈의 `enable_cluster_creator_admin_permissions = true` — **apply 한 주체에게만** 관리자 Access Entry 가 붙음. 다른 사람이 apply 하면 기존 주체의 Entry 가 지워질 수도 있음 |
| 해결 | creator 권한을 끄고 관리자를 `admin_principal_arns` 로 명시. 기존 Entry 는 `terraform state mv` 로 새 주소로 옮겨 **destroy 0 을 확인한 뒤** apply, 두 환경에서 `kubectl auth can-i '*' '*'` = yes 확인 |
| 배운 점 | "누가 실행했는가" 에 따라 결과가 달라지는 설정은 팀 운영에서 사고가 된다 — 권한은 코드에 명시적으로 |

### 7. GCP Terraform CI 의 403

| | |
|---|---|
| 증상 | GCP standby 의 첫 CI plan 이 `storage.buckets.getIamPolicy` 403 으로 실패 (인증·state init 은 성공) |
| 원인 | plan SA 에 준 `roles/viewer` 에는 **버킷 IAM 정책 조회 권한이 없음** — refresh 가 버킷 IAM 멤버를 읽다 실패 |
| 해결 | plan·apply SA 에 읽기 전용 `roles/iam.securityReviewer` 추가 (apply 도 refresh 를 하므로) |
| 배운 점 | 최소 권한은 "plan 이 읽는 것" 까지 포함해 설계한다 |

### 8. plan 코멘트가 jq 에서 실패

| | |
|---|---|
| 증상 | Terraform plan 요약을 PR 코멘트로 남기는 기능([5번 문서](05-iac-governance.md)) 머지 후, 코드 리뷰 중 plan 성공 경로가 동작하지 않을 것을 발견 |
| 원인 | `hashicorp/setup-terraform` 의 기본값 `terraform_wrapper: true` 가 stdout 에 `[command]...` 줄을 덧붙여 `terraform show -json` 결과를 jq 가 읽지 못함 |
| 해결 | `terraform_wrapper: false` (wrapper 출력을 쓰는 단계가 없음을 확인), apply 워크플로와 설정 통일 |
| 배운 점 | 같은 레포의 다른 워크플로가 이미 다르게 설정해 둔 데는 이유가 있다 — 새 워크플로는 기존 설정부터 비교 |

---

### 검증: 클러스터 재생성 28분

1~5번을 고친 뒤, 정말 사람 손 없이 되는지 확인하려고 dev 의 30-cluster 만 **destroy → apply** 했습니다 (network·data 는 유지, 2026-12-03).

| 시각 (KST) | 단계 |
|---|---|
| 14:24 | EKS 생성 시작 |
| 14:33 | EKS ACTIVE |
| 14:37 | ArgoCD root Application 생성 |
| 14:40 | ExternalSecret Ready |
| 14:42 | db-migration Complete |
| **14:52** | **Application 12개 Synced/Healthy, ALB HTTP 200** |

- 사람 개입 **0회**, Pod Identity(Grafana·Loki·Karpenter·ESO·LBC)도 처음부터 주입돼 재시작 불필요
- 그 과정에서 새로 찾은 것도 바로 이슈로 처리: Gateway 설정 순서(5번), 첫 sync 의 HPA 일시 Degraded(메트릭이 아직 없어서 — retry 로 해소됨을 확인하고 문서화), **지워진 ALB 를 가리키는 DNS**(재생성 절차에 DNS root CI 재apply 추가)
- destroy 전 정리(auto-sync 끄기 → Gateway·NodePool 삭제 → destroy)와 apply 후 작업(kubeconfig·DNS)을 **재생성 절차 문서**로 남김

---

## 근거 (원본 PR)

| # | 링크 |
|---|---|
| 1 | [infra#96](https://github.com/JWDJM/point-infra/pull/96) |
| 2 | [infra#102](https://github.com/JWDJM/point-infra/pull/102) |
| 3 | [infra#104](https://github.com/JWDJM/point-infra/pull/104) |
| 4 | [infra#170](https://github.com/JWDJM/point-infra/pull/170) |
| 5 | [infra#186](https://github.com/JWDJM/point-infra/pull/186) |
| 6 | [infra#192](https://github.com/JWDJM/point-infra/pull/192) |
| 7 | [infra#165](https://github.com/JWDJM/point-infra/pull/165) |
| 8 | [infra#226](https://github.com/JWDJM/point-infra/pull/226) |
| 재생성 | 결과 [infra#178](https://github.com/JWDJM/point-infra/issues/178) · 절차 [infra#184](https://github.com/JWDJM/point-infra/pull/184) · HPA [infra#189](https://github.com/JWDJM/point-infra/pull/189) |
