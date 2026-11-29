# 다른 PC에서 작업 이어하기 (AI 컨텍스트 및 요약)

이 문서는 인하공업전문대학 컴퓨터정보공학과 2026-2학기 **DevOps** 과목 실습·개인 프로젝트를 다른 PC로 옮겨 바로 이어갈 수 있도록 현재 상태와 남은 할 일을 정리한 파일입니다.

---

## 1. 기본 정보 및 저장소 현황

- **학생 / 학번**: 이재원 (`202208175`) / GitHub 아이디: `jaewonlee02`
- **기존 공개 저장소 (`origin`)**: `https://github.com/jaewonlee02/devops.git`
  - **주의**: 아직 건드리지 않은 원본 상태입니다.
  - 기본 브랜치가 `hi`로 되어 있어 `hi`(2~7주차)와 `main`(10~13주차 일부)이 갈라져 있고, PR `#1`, `#4`~`#10`이 미머지 상태입니다.
  - **절대 머지 금지 브랜치**: `ops/revert-scale` (PR `#7`) — `guestbook/` 파일 17개를 삭제하는 커밋이 들어 있습니다.
- **정리 완료된 비공개 저장소 (`private`)**: `https://github.com/jaewonlee02/devops-private.git`
  - 로컬에서 깔끔하게 통합·복구·정리한 결과물이 **`main` 브랜치**에 모두 올라가 있습니다.
  - 태그 6개(`week06`, `week07`, `week09`, `week10`, `week11`, `week12`)도 함께 푸시되어 있습니다.

---

## 2. 지금까지 완료한 작업 (`devops-private`의 `main` 기준)

1. **브랜치 통합 및 코드/보안 복구**
   - `hi` 브랜치의 루트 `README.md`, `week02`~`week07` 정리·캡처, 주석 달린 `guestbook/Dockerfile`, `Dockerfile.bad`, `Dockerfile.custom`, `templates/index.html`을 `main`으로 병합
   - `guestbook/app.py` 끝의 문법 오류(`def broken(:`) 제거
   - `guestbook/tests/test_app.py`를 `unittest` 전체 코드(`GuestbookTest`, `setUp`, `test_health`, `test_add_and_read`)로 복구
   - `.github/workflows/build.yml` 추가 (Ruff 린트 + `unittest` + QEMU/Buildx 멀티 아키텍처 빌드 & GHCR 푸시)
   - `argocd-application.yaml`을 `ops/argocd-app` 브랜치에서 루트로 가져옴 (`repoURL: https://github.com/jaewonlee02/devops.git`, `targetRevision: main`)
   - `guestbook/k8s/secret.yaml`을 `git rm --cached`로 Git 추적에서 제외하고 `.gitignore`에 추가, 대신 `guestbook/k8s/secret.yaml.example`(`CHANGE_ME`) 생성

2. **PPT 11 & 13 기준 개인 프로젝트 설정 변경 및 문서화**
   - `guestbook/k8s/configmap.yaml`: `APP_TITLE: "이재원(202208175)의 DevOps 방명록"`, `THEME_COLOR: "#2563eb"`
   - `guestbook/k8s/deployment.yaml`: `replicas: 3`
   - `guestbook/k8s/service.yaml`: `nodePort: 30090`
   - `guestbook/templates/index.html`: `<span class="badge">Project CI/CD</span>` 배지 추가 (기존 `닉네임`, `방문 {{ visits * 100 }}회` 커스터마이징 유지)
   - `project/README.md`: 아키텍처, 기술 스택, 복붙 가능한 실행 방법, 배포 절차, 설정/Probe 설명, 트러블슈팅 실패담 3개, 도구 소감, 3분 발표 대본 포함 작성

3. **누락되었던 주차별 README 및 목차·태그 보완**
   - `week09/README.md`, `week10/README.md`, `week11/README.md`, `week12/README.md`, `week13/README.md` 작성 완료 (기존 `week05`~`week07` 평서체·표 양식에 맞춤)
   - 루트 `README.md` 목차를 2~14주차 순서대로 갱신
   - `week06`, `week07`, `week09`, `week10`, `week11`, `week12` 태그 부여 및 푸시

---

## 3. 다른 PC에서 남은 할 일 (체크리스트)

1. **GHCR 패키지 권한 연결 및 CI 초록✓ 확인**
   - 현재 `devops-private`의 Actions 실행 `#46254757562`에서 `ruff` 린트·`unittest`·멀티 아키텍처 빌드는 모두 통과했으나, 마지막 푸시 단계에서 `denied: permission_denied: write_package`로 실패했습니다.
   - 해결: `https://github.com/jaewonlee02?tab=packages` → `guestbook` → `Package settings` → `Manage Actions access` → `Add Repository`에서 `devops-private`(및 최종 반영할 `devops`)에 **Role: `Write`** 부여 후 Actions 재실행
   - 생성된 짧은 커밋 해시(7자리) 이미지 태그를 `guestbook/k8s/deployment.yaml`의 `image:`에 반영하면 PPT 11 `#53` 마지막 항목까지 완료됩니다.

2. **실습 PC (WSL2 / Docker Desktop / minikube)에서 실제 실행·캡처 보완**
   - 이전 작업 PC에는 Docker/minikube가 없어 클러스터 실행 스크린샷은 아직 넣지 못했습니다.
   - 실습 PC에서 아래를 실행해 캡처 후 `week09`~`week11`, `project/README.md`에 추가하면 좋습니다:
     - `minikube start --driver=docker` → `kubectl get nodes`
     - `kubectl apply -f guestbook/k8s` → `minikube service guestbook` (`NodePort 30090`, 파란 테마 `#2563eb`, 제목 `이재원(202208175)의 DevOps 방명록`, `replicas: 3`)
     - Probe 고의 오류(`/devops` 패치 → `RESTARTS` 증가 / `describe` Events 확인 → `apply`로 `/healthz` 원복)

3. **최종 제출용 공개 저장소(`jaewonlee02/devops`)에 깔끔하게 반영하기**
   - 공개 저장소에 올리기 전에 개인 대화 백업 폴더인 `_handoff/`는 반드시 삭제합니다 (`git rm -r _handoff && git commit -m "chore: remove handoff notes"`).
   - `jaewonlee02/devops`의 기본 브랜치를 GitHub `Settings → General → Default branch`에서 `hi` → **`main`**으로 변경합니다.
   - 꼬여 있던 PR(`#1`, `#4`~`#10`, 특히 `ops/revert-scale`)을 닫고 불필요한 브랜치를 정리합니다.
   - 정리된 `main` 브랜치와 태그(`week06`~`week12`)를 `jaewonlee02/devops`로 푸시하고, `Settings → Rulesets`에서 `main` 브랜치 보호(PR 필수 + `build` 체크 필수)를 설정합니다.

4. **14주차 3분 발표 준비**
   - 일정: A반 12월 2일 / B반 12월 3일 / C반 11월 30일 (개인별 3분 내외)
   - `project/README.md`의 9번 섹션("3분 발표 대본 요약")을 바탕으로 아키텍처·설정 변경·실패담 3가지를 본인 말로 설명할 수 있게 숙지하세요.

---

## 4. 새 PC에서 AI에게 그대로 붙여넣을 시작 프롬프트

아래 내용을 복사해 새 PC의 AI 대화창에 붙여넣으면 맥락을 바로 이어서 작업할 수 있습니다:

```text
지금 이 저장소는 인하공전 컴정과 DevOps(202208175 이재원, jaewonlee02) 개인 프로젝트 백업 레포(devops-private)입니다.
먼저 `_handoff/RESUME_PROMPT.md`와 `_handoff/NEXT_PC_GUIDE.md`를 읽고 현재 상태를 파악해 주세요.
필요하면 `_handoff/CONVERSATION_LOG.md`에서 이전 대화 세부 내용을 확인하세요.
이제 이어서 (1) GHCR 패키지 권한 연결 후 GitHub Actions 초록✓ 확인 및 deployment.yaml 이미지 태그 반영, (2) minikube 실행 캡처 보완, (3) `_handoff/` 삭제 후 최종 공개 레포 `jaewonlee02/devops`의 `main` 정리 및 브랜치 보호 설정을 도와주세요.
```
