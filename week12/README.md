# 12주차: GitHub Actions CI와 브랜치 보호 정리

## 1. 오늘 배운 핵심 내용
- CI(지속적 통합)와 CD(지속적 제공 / 지속적 배포)의 차이
- GitHub Actions 구조(`workflow`, `on` trigger, `job`, `step`, `runner`)와 표현식(`${{ }}`)
- 종료 코드(`0`만 성공, 그 외 실패)를 기준으로 통과 여부를 판정하는 원리
- `ruff` 린트와 `unittest` 테스트로 문법 오류·오타·동작 오류 사전 차단
- 커밋 해시 태깅 전략과 `secrets.GITHUB_TOKEN` 기반 `ghcr.io` 자동 푸시
- 브랜치 보호 규칙으로 검사 통과 전 `main` 머지 차단

---

## 2. 지난주와 달라진 점
11주차까지는 코드를 고칠 때마다 사람이 직접 `docker build → docker push → kubectl set image`를 반복해야 했고, 문법 오류나 테스트 실패가 있는 코드도 실수로 `main`에 들어갈 위험이 있었다.

12주차에서는 [.github/workflows/build.yml](../.github/workflows/build.yml)과 [test_app.py](../guestbook/tests/test_app.py)를 추가해, PR과 푸시가 발생할 때마다 자동으로 코드 검사·테스트·멀티 아키텍처 이미지 빌드가 실행되도록 구성했다.

## 3. CI / CD와 GitHub Actions 구조
| 용어 | 의미 | 핵심 역할 |
| :--- | :--- | :--- |
| **CI** (Continuous Integration) | 지속적 통합 | 코드를 합칠 때마다 자동 검사·테스트·빌드 수행 |
| **CD** (Continuous Delivery) | 지속적 제공 | 언제든 배포 가능한 상태를 유지하며 운영 반영은 승인 포함 가능 |
| **CD** (Continuous Deployment) | 지속적 배포 | 검증을 통과한 변경사항을 운영 환경까지 자동 반영 |

```text
[코드 푸시 / PR]
   │
   ▼ (ubuntu-latest Runner)
[1. checkout] -> [2. Python 3.12] -> [3. ruff 린트] -> [4. unittest] -> [5. QEMU/Buildx] -> [6. GHCR 푸시 (main push만)]
```

- **읽는 순서**: `on:`(언제) → `runs-on:`(어디서) → `steps:`(무엇을).
- **`uses` vs `run`**: `uses`는 다른 사람이 만든 검증된 액션(`actions/checkout@v7` 등)을 가져다 쓰고, `run`은 셸 명령어를 직접 실행한다.
- **종료 코드 기준**: 화면 출력이 아니라 각 단계의 종료 코드가 `0`일 때만 초록 표시로 성공하고, `0`이 아니면 즉시 파이프라인이 중단된다.
- **표현식 구분**: Docker Compose는 `${VAR}`, Kubernetes `args`는 `$(VAR)`, GitHub Actions는 `${{ ... }}`를 사용한다.

## 4. 테스트 코드와 워크플로 구성
[test_app.py](../guestbook/tests/test_app.py)는 Redis 없이 메모리 모드(`REDIS_HOST: ''`)로 앱 핵심 경로를 검증한다.

- `test_health`: `GET /healthz` 요청 시 상태 코드 `200`과 JSON `status == 'ok'`를 확인한다.
- `test_add_and_read`: `POST /add` 요청 시 리다이렉트(`302`)와 `/api/entries` JSON 목록에 방명록 글이 저장되었는지 확인한다.

| 검사 방식 | 확인 대상 | 예시 (`print(APP_TITL)` 오타) |
| :--- | :--- | :--- |
| `python -m compileall` | 파이썬 문법 파싱 가능 여부만 확인 | 통과 (실행 시 런타임 오류) |
| `ruff check . --select=E9,F` | 문법 오류(`E9`)와 미정의 이름·미사용 import(`F`) 탐지 | **`F821 Undefined name` 차단** |
| `unittest` | 실제 엔드포인트 응답 코드와 JSON 결과 검증 | 상태 코드/로직 오류 차단 |

`latest` 태그만 덮어쓰면 이전 버전 추적과 롤백이 어려워지므로, `docker/metadata-action@v6`으로 짧은 커밋 해시(7자리)를 태그로 붙이고 `main` 브랜치 푸시일 때만 `latest`와 함께 `ghcr.io`에 게시한다. 이때 `PR`에서는 `push: false`로 빌드 검증만 수행한다.

## 5. 빨간 표시에서 초록 표시로, 그리고 브랜치 보호
실습 중 고의로 세 단계 실패를 만들어 확인하는 과정은 다음과 같다.
1. **문법 오류 (`def broken(:`)**: `ruff` 린트 단계에서 `invalid-syntax`로 실패한다.
2. **변수명 오타 (`APP_TITL`)**: `compileall`은 통과하지만 `ruff`에서 `F821`로 실패한다.
3. **로직 오류 (`/healthz` 500 반환)**: `ruff`는 통과하지만 `unittest`에서 `AssertionError: 500 != 200`으로 실패한다.

| 실패/복구 경험 (실제 저장소 기준) | 확인 및 조치 내용 |
| :--- | :--- |
| `app.py` 문법 오류 및 `test_app.py` 누락 | 기존 `main`의 `guestbook/app.py` 끝에 `def broken(:`가 남아 있었고, `test_app.py`의 `import`/`class GuestbookTest` 선언부가 빠져 있었다. 두 파일을 정상 복구하고 `build.yml`을 추가해 해결했다. |
| `devops-private` Actions 실행 (`#46254757562`) | 첫 실행에서는 `ruff` 린트, `unittest`, `linux/amd64,linux/arm64` 빌드까지 모두 통과했으나 마지막 푸시 단계에서 `denied: permission_denied: write_package`가 발생했다. 교안 안내대로 GitHub Packages의 `guestbook` 패키지 설정(`Manage Actions access`)에서 해당 저장소에 `Write` 권한을 추가한 뒤 재실행하여 `ghcr.io/jaewonlee02/guestbook:e06edcd` 푸시까지 초록 표시로 통과했다. |

CI 자체는 검사를 실행할 뿐 머지를 막지 않으므로, GitHub 저장소 `Settings → Rulesets`(또는 Classic branch protection)에서 `main` 브랜치에 **Require a pull request before merging**과 **Require status checks to pass (`build`)**를 설정해야 깨진 코드의 머지를 차단할 수 있다.

## 6. 혼자 해보기

| 기록할 항목 | 확인한 내용 |
| :--- | :--- |
| `test_app.py`와 `.github/workflows/build.yml` 작성 | [test_app.py](../guestbook/tests/test_app.py)와 [build.yml](../.github/workflows/build.yml)을 저장소에 반영했고, `devops-private` 푸시 시 워크플로가 자동 실행되어 `ruff` 린트, `unittest`, 멀티 아키텍처 빌드 단계 통과를 확인했다. |
| GHCR `Manage Actions access` 및 이미지 확인 | 첫 실행에서 `write_package` 권한 오류가 확인되어 패키지 설정에서 저장소(`devops-private`, `devops`)에 `Write` 권한을 연결한 뒤 재실행하여 `ghcr.io/jaewonlee02/guestbook:e06edcd` 및 `:latest` 게시를 확인했다. |
| `main` 브랜치 보호 규칙 설정 | `Rulesets`에서 `Require a pull request before merging`과 `Require status checks to pass (build)` 적용 절차를 정리했다. *(GitHub 웹 설정에서 최종 활성화 확인 필요)* |
| 머지 후 `main`에 `week12` 태그 부여 | 브랜치 보호 환경에서는 보고서 추가도 PR → 검사 통과 → Squash Merge 순으로 진행하며, 스쿼시 머지 시 새 커밋이 생성되므로 반드시 머지가 끝난 `main`에 `week12` 태그를 단다. |
