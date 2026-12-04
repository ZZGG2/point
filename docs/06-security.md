# 6. 보안 개선

> **요약** — 공급망(이미지 CVE), 인증 공백, 비즈니스 로직 결함, 비밀 관리를 각각 찾아 고쳤습니다.
> 고칠 때마다 **"고친 것이 다른 곳을 깨지 않는지"** — 프론트 화면, 배포 중 버전 혼재, 기존 가입자 — 를 함께 확인했습니다.

---

## 6-1. 이미지 CRITICAL CVE 0건

CI 의 Trivy 스캔이 CRITICAL 을 찾으면 이미지 push 가 막히도록 되어 있어, CVE 가 곧 **배포 중단**이었습니다.

| 대상 | 문제 | 해결 |
|---|---|---|
| 백엔드 (1차) | tomcat·netty CRITICAL CVE | Spring Boot BOM 버전을 덮어써 패치 버전으로 고정 — 팀 결정이 필요한 나머지 2건은 분리 |
| 백엔드 (2차) | spring-webmvc CVE 2건은 **Spring Framework 7.0.9+** 에서만 수정 | **Spring Boot 3.5 → 4.1.3** 업그레이드를 ADR 로 제안·승인 후 적용 (Jackson 3, Testcontainers 2, 스타터 이름 변경 대응), 1차의 버전 덮어쓰기 제거 |
| web (1차) | 베이스 `nginx-unprivileged:1.27-alpine` 의 OpenSSL·brotli CRITICAL 3건으로 **web 만 배포 파이프라인이 멈춤** | 빌드 때 `apk upgrade` 로 Alpine 보안 패치 적용 → 파이프라인 복구 |
| web (2차) | 비공식 베이스 이미지의 갱신이 멈춰 nginx 자체 CVE 4건 남음 | **공식 `nginx:1.30-alpine`** 으로 옮기고 비루트 설정(uid 101, pid·임시 디렉터리 이동)을 Dockerfile 에서 직접 — 설정이 실제로 바뀌었는지 빌드 중 `grep` + `nginx -t` 로 검증해 **조용히 루트로 돌지 않게** |

## 6-2. 인증 없이 열린 운영 API

**발견** — 설계·코드·실제 배포를 대조하다가 운영 API `/api/system/**` 가 **인증 없이** 외부에 열려 있고, 여기에 **전체 원장 집계**까지 포함된 것을 찾았습니다.

**선택지**

| 방식 | 판단 |
|---|---|
| **A. 로그인(JWT) 필수** | 프론트 관리자 화면이 이미 로그인 뒤에 있고 토큰을 붙여 보냄 → 화면 수정 없이 즉시 적용 → **채택** |
| B. 관리자 역할 | 가장 정확하지만 JWT 에 역할이 없어 스키마·발급 로직 변경 필요 → 후속 |
| C. Gateway 에서 경로 차단 | 관리자 화면이 바로 깨짐 |

**결과** — 서비스 4개의 보안 설정에서 공개 경로를 빼고, OpenAPI 계약도 함께 수정. 토큰 없이 401 / 있으면 200 테스트 추가. 인프라 스크립트 중 이 API 를 인증 없이 부르는 곳이 없음을 확인. 남은 한계(로그인한 일반 사용자는 볼 수 있음)는 PR 에 명시.

## 6-3. 정답을 확인하지 않던 퀴즈

**발견** — 요구사항은 "퀴즈 **정답 시** 선착순 지급" 인데, 판정 로직이 정답을 확인하지 않아 **아무 답이나 내도 당첨 경쟁**에 들어갔습니다.

**해결**

- 이벤트 생성 시 정답을 정규화(NFKC → 모든 공백 제거 → 소문자)해 저장, 제출한 답도 같은 규칙으로
- 비교는 **Lua 판정 스크립트 안에서** 중복 확인·재고 차감과 원자적으로 — 정답 확인과 당첨 사이에 끼어들 틈 없음
- **오답도 참여 기회를 소모** (1인 1회) — 피크 시 답을 바꿔 연달아 보내는 무차별 대입 차단
- 오답은 `422 WRONG` — 프론트가 HTTP 상태로 결과를 구분하므로 기존 `200 낙첨` 과 분리, 프론트·런북·부하 테스트 스크립트를 연계 수정
- 정답·오답이 섞인 50건 동시 제출 테스트로 **정답자 중에서만 재고만큼 당첨** 확인

**배포 안전성** — 자동 리뷰가 "배포 전에 만든 이벤트는 정답이 없어 제출은 410 인데 현황 API 는 열림으로 보인다", "로컬 초기화 도중 제출이 이전 정답으로 판정될 수 있다" 를 지적했고, 현황의 열림 조건에 정답 존재를 추가하고 초기화 순서를 바꿔 반영했습니다. 롤링 배포 중 구·신 버전 혼재는 코드가 아닌 운영 규칙(퀴즈 진행 중 배포 금지)으로 런북에 적었습니다.

## 6-4. 약한 비밀번호 정책

- 가입 규칙이 "영문 + 숫자 8자" 라 `pass1234` 가 허용 → **대·소문자·숫자·특수문자 각 1자, 8~64자, 공백·한글 제외**로 강화
- 어긴 조건마다 **다른 에러 코드** — 공통 모듈(팀 규칙상 수정 금지)은 건드리지 않고 서비스 도메인 에러 코드로 구현
- **로그인에는 적용하지 않음** — 규칙 강화 전 가입자가 로그인하지 못하는 일을 막고, 이를 테스트로 고정
- 프론트도 같은 순서·조건으로 검증하고, 입력 중 조건 충족을 체크 목록으로 보여줌 (화면 낭독기용 텍스트 포함) — 서버와 프론트를 **함께 승격**하도록 PR 에 명시

## 6-5. 비밀 관리 원칙

- **Public 레포에 계정 ID·프로젝트 ID 0건** — 이미지 주소는 Terraform 이 apply 시점에 주입 ([3번 문서](03-gitops-pipeline.md))
- Terraform 이 Secrets Manager 에 **빈 칸**만 만들고 값은 사람이 넣음, 파드는 External Secrets + Pod Identity 로 읽음
- AI 도구는 Secret 값을 읽지 않는다는 규칙을 팀 공통 규칙에 명시 ([5번 문서](05-iac-governance.md#5-3-실제-환경-운영-작업-등급))
- 설계상 "애플리케이션 레벨 암호화" 인 개인정보 컬럼이 **실제로는 평문**인 것을 현황 대조에서 찾아, 키 관리 방식 결정을 포함한 구현 이슈로 등록

---

## 근거 (원본 PR)

| 구분 | 링크 |
|---|---|
| CVE | [backend#11](https://github.com/JWDJM/point-backend/pull/11) · [backend#12](https://github.com/JWDJM/point-backend/pull/12) · ADR-0021 [infra#42](https://github.com/JWDJM/point-infra/pull/42) · [frontend#36](https://github.com/JWDJM/point-frontend/pull/36) · [frontend#43](https://github.com/JWDJM/point-frontend/pull/43) |
| 운영 API 인증 | [backend#59](https://github.com/JWDJM/point-backend/pull/59) |
| 퀴즈 정답 검증 | [backend#60](https://github.com/JWDJM/point-backend/pull/60) · [frontend#50](https://github.com/JWDJM/point-frontend/pull/50) · [infra#219](https://github.com/JWDJM/point-infra/pull/219) |
| 비밀번호 정책 | [backend#61](https://github.com/JWDJM/point-backend/pull/61) · [frontend#51](https://github.com/JWDJM/point-frontend/pull/51) |
| 현황 대조 | [infra#228](https://github.com/JWDJM/point-infra/pull/228) · 암호화 이슈 [backend#62](https://github.com/JWDJM/point-backend/issues/62) |
