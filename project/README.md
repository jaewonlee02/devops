# 방명록 (DevOps 개인 프로젝트 완주 기록)

- **작성자**: 202208175 이재원 (인하공업전문대학 컴퓨터정보공학과)
- **GitHub**: `jaewonlee02` (`jaewonlee02/devops`)
- **기반 애플리케이션**: 6주차부터 이어온 Python/Flask + Redis 방명록(`guestbook`)

---

## 1. 프로젝트 개요 및 설정 변경 내역

6주차에 작성한 방명록 웹 애플리케이션을 출발점으로, **Docker 이미지 빌드 → Docker Compose 다중 컨테이너 → Kubernetes 배포/설정/헬스체크 → GitHub Actions CI → Argo CD GitOps → Prometheus/Grafana 모니터링**까지 DevOps 전체 파이프라인을 완주하고 그 과정과 트러블슈팅을 기록한 문서입니다.

단순히 예제 파일을 그대로 실행하는 것이 아니라, 실제 설정 값을 직접 바꾸고 의도적인 장애 실험을 거쳐 동작 원리를 확인했습니다.

| 항목 | 변경 전 (기본값) | 변경 후 (본인 프로젝트 설정) | 수정 파일 / 적용 방식 |
| :--- | :--- | :--- | :--- |
| **`APP_TITLE`** | `"방명록 (k8s)"` | `"이재원(202208175)의 DevOps 방명록"` | `guestbook/k8s/configmap.yaml` |
| **`THEME_COLOR`** | `"#16a34a"` (초록) | `"#2563eb"` (파랑) | `guestbook/k8s/configmap.yaml` |
| **`replicas`** | `2` | `3` | `guestbook/k8s/deployment.yaml` |
| **`nodePort`** | `30080` | `30090` | `guestbook/k8s/service.yaml` |
| **UI 코드 변경** | 기본 메타 배지 2개 | `<span class="badge">Project CI/CD</span>` 배지 추가 | `guestbook/templates/index.html` |
| **Probe 오류/원복 실험** | `/healthz` | `/devops`로 패치(`404` 실패·`RESTARTS` 증가 관찰) 후 `/healthz` 원복 | `kubectl patch` → `kubectl apply -f guestbook/k8s/deployment.yaml` |
| **이미지 태그 관리** | `:v1` 고정 | GitHub Actions로 멀티 아키텍처 빌드 후 `:커밋해시(7자리)` 태그 확인 및 반영 | `.github/workflows/build.yml` → `guestbook/k8s/deployment.yaml` |

> **참고**: `guestbook/templates/index.html`에는 이전 주차부터 적용한 커스터마이징(`placeholder="닉네임"`, `방문 {{ visits * 100 }}회`, `첫 글의 주인공이 되어주세요!`)도 그대로 유지되어 있으며, 이번 프로젝트에서 `Project CI/CD` 배지를 추가해 코드 수정 → CI 빌드 → 새 이미지 태그 반영 흐름을 확인할 수 있도록 구성했습니다.

---

## 2. 아키텍처 및 전체 파이프라인

### 시스템 아키텍처

```text
코드 ──git push──▶ GitHub (jaewonlee02/devops)
                      │ PR + Branch Protection
                      ▼
            GitHub Actions ──Lint(ruff) & Test(unittest) & Build──▶ ghcr.io/jaewonlee02/guestbook:<short-sha>
                                                                              │ 이미지 pull
                                                                              ▼
┌──────────────────────────────── Kubernetes (minikube) ──────────────────────────────────┐
│  [Service: guestbook, NodePort 30090]                                                   │
│        │ selector: app=guestbook                                                        │
│        ▼                                                                                │
│  [Deployment: guestbook, replicas: 3] ── Pod 1 / Pod 2 / Pod 3  ◀── ConfigMap, Secret   │
│        │                                  (liveness: /healthz, readiness: /readyz)      │
│        ▼                                                                                │
│  [Service: redis, ClusterIP 6379] ── [Deployment: redis] ── Pod                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
                  ▲
사용자 ──브라우저──┘ (minikube service guestbook / NodeIP:30090)
```

### CI/CD & GitOps 전체 흐름

```text
코드 수정 ──▶ git push ──▶ PR ──▶ CI (ruff 린트, unittest, 멀티아키 빌드) ──▶ ghcr.io 이미지 게시
    ▲            Branch Protection                                                  │
    │                                                                               │
    │                                   deployment.yaml image 태그 변경 PR          │
    │                                                                               ▼
모니터링 ◀──── 운영 (k8s: 자가 치유, 롤링 업데이트 등) ◀──── Argo CD가 Git(main)에 Sync
```

---

## 3. 기술 스택

| 구분 | 사용 기술 |
| :--- | :--- |
| **OS / 개발 환경** | Windows 11, WSL2 (Ubuntu 24.04), Bash |
| **버전 관리 / 협업** | Git, GitHub, GitHub CLI (`gh`) |
| **애플리케이션 / DB** | Python 3.12, Flask 3.0.3, Redis 7-alpine, Nginx (Alpine) |
| **컨테이너** | Docker, Docker Desktop, Docker Compose, Docker Buildx (`linux/amd64`, `linux/arm64`) |
| **오케스트레이션** | Kubernetes, minikube, kubectl |
| **CI/CD & GitOps** | GitHub Actions, Ruff (`--select=E9,F`), Python `unittest`, GHCR (`ghcr.io`), Argo CD |
| **모니터링** | metrics-server (`kubectl top`), Helm, Prometheus, Grafana |

---

## 4. 실행 방법

### 방법 A: Kubernetes (`minikube`) 실행

```bash
# 1. 로컬 쿠버네티스 클러스터 시작
minikube start --driver=docker

# 2. 저장소 클론 및 이동
git clone https://github.com/jaewonlee02/devops.git
cd devops

# 3. Secret 매니페스트 준비 (.gitignore에 의해 secret.yaml은 추적 제외됨)
cp guestbook/k8s/secret.yaml.example guestbook/k8s/secret.yaml
# 필요 시 guestbook/k8s/secret.yaml 내부 REDIS_PASSWORD 수정

# 4. Kubernetes 리소스 일괄 배포 (ConfigMap, Secret, Redis, Guestbook, Service)
kubectl apply -f guestbook/k8s

# 5. Pod 및 Service 정상 기동 확인 (guestbook Pod 3개, redis Pod 1개, NodePort 30090)
kubectl get pods,svc

# 6. 브라우저 접속 URL 열기
minikube service guestbook
```

### 방법 B: Docker Compose 실행 (로컬 빠른 실행)

```bash
# 1. 방명록 폴더로 이동
cd guestbook

# 2. 환경변수 파일 준비 (.gitignore에 의해 .env는 추적 제외됨)
cp .env.example .env
# .env 파일의 REDIS_PASSWORD를 원하는 값으로 수정

# 3. Nginx + Web(3개) + Redis 실행
docker compose up -d --scale web=3

# 4. 상태 확인 후 브라우저에서 http://localhost:8080 접속
docker compose ps
```

---

## 5. 배포 절차 (CI/CD & GitOps)

1. **브랜치 작업 & PR 생성**: `main` 직접 수정 대신 기능 브랜치(예: `feature/ui-badge`)에서 코드를 수정하고 Pull Request를 생성합니다.
2. **CI 자동 검증 (`.github/workflows/build.yml`)**:
   - `actions/checkout@v7` → `actions/setup-python@v7` (Python 3.12)
   - `ruff check . --select=E9,F`: 문법 오류와 미정의 변수/미사용 import 정적 검사
   - `python -m unittest discover -s tests -v`: `REDIS_HOST=''` 메모리 모드로 `/healthz`, `/add`→`/api/entries` 테스트
   - QEMU + Buildx로 `linux/amd64`, `linux/arm64` 멀티 아키텍처 이미지 빌드 (PR 단계에서는 푸시하지 않고 빌드 성공 여부만 검증)
3. **이미지 게시 (`ghcr.io`)**: PR이 `main`에 머지되면 `secrets.GITHUB_TOKEN`으로 `ghcr.io`에 로그인해 `ghcr.io/jaewonlee02/guestbook:<short-sha>`와 `:latest` 태그로 이미지를 푸시합니다.
4. **GitOps 반영 (`argocd-application.yaml`)**:
   - `guestbook/k8s/deployment.yaml`의 `image:`를 새로 게시된 `<short-sha>` 태그로 바꾸는 PR을 머지합니다.
   - `argocd` 네임스페이스의 Argo CD Application이 `main` 브랜치의 `guestbook/k8s` 경로를 감지하고(`prune: true`, `selfHeal: true`), 무중단 롤링 업데이트로 클러스터에 반영합니다.

---

## 6. 설정 (ConfigMap / Secret / Resources / Probe)

### 설정 분리 이유
- *Build once, run anywhere* (12-Factor App의 Config 원칙): 애플리케이션 이미지는 그대로 두고 환경별 설정(`APP_TITLE`, `THEME_COLOR`, `REDIS_HOST` 등)만 외부에서 주입해 재빌드 없이 개발/운영 설정을 전환할 수 있습니다.
- 또한 Pod는 언제든 삭제 후 재생성될 수 있으므로(Stateless), 방명록 데이터는 Pod 내부 메모리가 아닌 Redis 서비스(`redis:6379`)에 저장합니다.

### ConfigMap과 Secret 구성

| 리소스 | 파일 | 주요 키 | 설명 |
| :--- | :--- | :--- | :--- |
| **`guestbook-config`** (`ConfigMap`) | `guestbook/k8s/configmap.yaml` | `APP_TITLE`, `THEME_COLOR`, `REDIS_HOST`, `REDIS_PORT` | 일반 환경 설정 (숫자/`#` 색상 코드는 문자열 따옴표 필수) |
| **`guestbook-secret`** (`Secret`) | `guestbook/k8s/secret.yaml.example` | `REDIS_PASSWORD` | Redis 비밀번호 (실제 파일 `secret.yaml`은 `.gitignore` 처리) |

- **Secret 주의점**: Kubernetes `Secret`의 `data`는 **암호화가 아니라 `base64` 인코딩**이므로, `kubectl get secret ... -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d` 명령으로 누구나 평문을 볼 수 있습니다. 따라서 실제 비밀값이 담긴 `secret.yaml`은 `.gitignore`에 등록해 Git 커밋을 막고, 저장소에는 `CHANGE_ME` 예시 파일(`secret.yaml.example`)만 보관합니다.
- ConfigMap 값을 수정한 뒤에는 이미 실행 중인 Pod 환경변수가 자동 갱신되지 않으므로 `kubectl rollout restart deployment guestbook`이 필요합니다.

### 자원 제한과 상태 점검 (Resources & Probe)

- **자원 제한 (`resources`)**:
  - `requests`: `memory: "64Mi"`, `cpu: "100m"` (스케줄러 노드 배치 기준)
  - `limits`: `memory: "128Mi"`, `cpu: "500m"` (메모리 초과 시 `OOMKilled`, CPU 초과 시 Throttling)
- **헬스체크 (`Probe`)**:
  - `livenessProbe` (`GET /healthz:5000`, `initialDelaySeconds: 5`, `periodSeconds: 10`, `failureThreshold: 3`): 프로세스가 응답 불능이면 컨테이너를 **재시작**합니다.
  - `readinessProbe` (`GET /readyz:5000`, `initialDelaySeconds: 3`, `periodSeconds: 5`): Redis 연결 실패 시 `503`을 반환해 재시작 없이 Service **트래픽만 차단**합니다.

**Probe 고의 오류 및 원복 실험 명령어**:
```bash
# 1. livenessProbe 경로를 존재하지 않는 /devops로 패치 (404 실패 유발)
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'

# 2. RESTARTS 증가 및 Events 확인
kubectl get pods -w
kubectl describe pod -l app=guestbook | tail -n 15

# 3. Git에 정의된 정상 설정(/healthz)으로 원복
kubectl apply -f guestbook/k8s/deployment.yaml
```

### 실제 minikube 실행 화면 캡처 (`NodePort 30090`)
- 파란 테마(`#2563eb`), `APP_TITLE`("이재원(202208175)의 DevOps 방명록"), `저장소: Redis`, `Pod/Host`, `Project CI/CD` 배지 및 방명록 등록(`minikube NodePort 30090 실배포 확인!`)까지 실제 클러스터에서 검증했습니다.

![minikube NodePort 30090 방명록 실배포 화면](images/guestbook-k8s-30090.png)

---

## 7. 트러블슈팅 기록 (실패담 4가지)

### 실패담 1: 기본 브랜치가 `hi`로 설정되어 `hi`/`main` 작업 분리 및 PR 미머지 꼬임
- **증상**: 9~13주차에 생성한 PR(#4~#10)이 `main`이 아닌 `hi` 브랜치를 대상으로 열려 머지되지 않았고, 저장소 첫 화면에서도 2~7주차 자료까지만 보였습니다.
- **확인**: `git branch -a`, `git log --oneline --graph --all`, GitHub PR 목록 조회를 통해 `hi`와 `main` 두 갈래로 커밋이 나뉜 사실을 확인했습니다.
- **원인**: 2주차 브랜치 실습 당시 `hi` 브랜치에 머문 상태에서 `gh repo create`를 실행해 GitHub 기본 브랜치가 `main` 대신 `hi`로 고정되었고, 이후 10~13주차 작업은 `main` 기반으로 진행되면서 브랜치가 갈라졌습니다.
- **조치**: 로컬 `main` 브랜치로 `origin/hi`를 병합해 2~7주차 과제물과 주석 달린 `Dockerfile`·커스텀 `index.html`을 10~13주차 K8s/CI 설정과 하나로 통합했습니다. 또한 `guestbook/` 17개 파일을 삭제하는 커밋이 들어 있던 `ops/revert-scale` 브랜치는 머지하지 않도록 제외했습니다.
- **배운 점**: 저장소 초기 기본 브랜치 설정이 이후 모든 PR과 협업 흐름을 좌우한다는 점을 배웠고, PR을 머지하기 전에 변경 파일(`diff`)을 반드시 확인해야 대량 삭제 사고를 막을 수 있음을 체감했습니다.

### 실패담 2: GHCR `write_package` 권한 거부로 이미지 푸시 실패
- **증상**: GitHub Actions(`#46254757562`) 실행 시 린트(`ruff`)·단위 테스트(`unittest`)·멀티 아키텍처 빌드까지 모두 통과했지만, 마지막 GHCR 푸시 단계에서만 `403` 오류로 실패했습니다.
- **확인**: `gh run view --log-failed`로 실패 로그를 조회해 `failed to push ghcr.io/jaewonlee02/guestbook:latest: denied: permission_denied: write_package` 메시지를 확인했습니다.
- **원인**: 6주차에 CLI(`docker push`)로 먼저 만들어 둔 `ghcr.io/jaewonlee02/guestbook` 패키지에 현재 저장소의 Actions 쓰기(`Write`) 권한이 연결되어 있지 않았습니다.
- **조치**: GitHub Packages `guestbook` 설정(`Manage Actions access`)에서 저장소를 추가하고 Role을 `Read`에서 **`Write`**로 변경한 뒤, 워크플로(`#46254757562`)를 재실행해 `ghcr.io/jaewonlee02/guestbook:e06edcd`와 `:latest` 푸시에 성공했습니다.
- **배운 점**: 워크플로 YAML(`permissions: packages: write`)만 설정해서는 부족하며, 기존 패키지 쪽 저장소 접근 권한(ACL)까지 맞물려야 자동 배포가 완성된다는 점을 배웠습니다.

### 실패담 3: `secret.yaml` Git 추적 노출 및 K8s Probe 장애·복구 실험
- **증상**: (1) Redis 비밀번호(`devops1234`)가 평문 `stringData`로 작성된 `guestbook/k8s/secret.yaml`이 저장소에 커밋되어 있었습니다. (2) minikube에서 `redis`를 0개로 줄이자 `guestbook` Pod가 `0/1 Running`이 되었고, `livenessProbe` 경로를 `/devops`로 패치하자 `RESTARTS`가 `1`로 증가하며 컨테이너가 재시작되었습니다.
- **확인**: `git ls-files guestbook/k8s/secret.yaml`로 추적 여부를 확인했고, minikube에서는 `kubectl get pods`로 `0/1 Running` 및 `RESTARTS 1 (6s ago)` 상태 변화를 직접 확인했습니다.
- **원인**: `.gitignore`에 `guestbook/k8s/secret.yaml`을 먼저 등록하지 않고 `git add`를 실행했기 때문이며, Probe 실험은 앱에 없는 `/devops` 경로를 지정해 HTTP `404`가 반환되면서 kubelet이 컨테이너 장애로 판단해 재시작했기 때문입니다.
- **조치**: `git rm --cached guestbook/k8s/secret.yaml`로 Git 추적에서 빼고 `.gitignore` 등록 및 `secret.yaml.example`(`CHANGE_ME`)을 추가했습니다. 클러스터는 `kubectl scale deployment redis --replicas=1`과 `kubectl apply -f guestbook/k8s/deployment.yaml`로 `/healthz` 선언형 상태로 원복했습니다.
- **배운 점**: Kubernetes `Secret`의 `base64`는 암호화가 아니므로 `.gitignore`를 파일 생성 전부터 챙겨야 하며, `readinessProbe`(트래픽 차단)와 `livenessProbe`(재시작)의 역할 차이를 장애 실험으로 명확히 구분할 수 있게 되었습니다.

### 실패담 4: `ConfigMap` YAML 따옴표 실수 및 변경 후 Pod 미반영 (`rollout restart`)
- **증상**: `configmap.yaml`에서 `APP_TITLE`과 `THEME_COLOR`를 수정해 `kubectl apply` 했는데도 웹 화면 제목·색상이 바뀌지 않거나, 색상(`#2563eb`)·포트(`6379`) 값에 따옴표를 빠뜨렸을 때 `expected "string"` 오류 및 빈 값 문제가 발생했습니다.
- **확인**: `kubectl exec deploy/guestbook -- printenv APP_TITLE THEME_COLOR`로 확인한 결과, ConfigMap 오브젝트는 바뀌었더라도 이미 실행 중인 Pod 내부 환경변수는 이전 값을 유지하고 있었습니다.
- **원인**: YAML에서는 `#` 뒤가 주석 처리되고 숫자는 정수형으로 해석되어 문자열 따옴표(`"..."`)가 필수이며, 환경변수는 컨테이너가 시작할 때 한 번만 주입되므로 실행 중 자동으로 갱신되지 않기 때문입니다.
- **조치**: `configmap.yaml`의 `"#2563eb"`, `"6379"` 값을 문자열 따옴표로 감싸 적용하고, `kubectl rollout restart deployment guestbook`을 실행해 Pod를 순차 교체한 뒤 브라우저에서 파란 테마와 새 제목이 반영된 것을 확인했습니다.
- **배운 점**: YAML 타입·주석 규칙(`"..."`)과 함께, 선언형 설정(`ConfigMap`)을 바꾼 뒤에는 `rollout restart` 및 `printenv`로 실제 Pod 내부 반영까지 확인하는 습관이 중요하다는 것을 배웠습니다.

---

## 8. 도구별 사용 소감 & 다시 프로젝트를 한다면 먼저 할 일

### 도구별 느낀 점
- **Docker / Docker Compose**: "내 컴퓨터에서는 되는데 다른 PC에서는 안 되는" 환경 차이 문제를 이미지 하나로 해결할 수 있었고, Compose로 `web`·`redis`·`nginx`를 한 번에 묶어 실행하고 `.env`로 비밀번호를 분리하는 구조가 직관적이었습니다.
- **Kubernetes**: 처음에는 Deployment, ReplicaSet, Pod, Service가 복잡해 보였지만, `Label`과 `Selector`로 연결되는 구조와 선언형 조정 루프(Desired vs Actual State)를 이해하고 나니 자가 치유·스케일링·무중단 롤링 업데이트가 왜 필요한지 분명해졌습니다.
- **GitHub Actions**: 코드가 올라갈 때마다 린트(`ruff`)와 단위 테스트(`unittest`), 멀티 아키텍처 이미지 빌드가 자동으로 실행되니 사람이 실수로 깨진 코드를 `main`에 합치는 사고를 시스템적으로 막을 수 있다는 점이 인상 깊었습니다.
- **Argo CD (GitOps)**: CI 서버가 클러스터에 직접 `kubectl apply`를 날리는 Push 방식과 달리, 클러스터 내부 Argo CD가 Git을 바라보고 `selfHeal`과 `prune`으로 상태를 맞추는 Pull 방식이 왜 보안과 변경 이력 관리에 유리한지 체감했습니다.

### 다시 프로젝트를 진행한다면 먼저 할 일
1. **기본 브랜치와 브랜치 보호 규칙부터 확인하기**: 첫 저장소 생성 시 기본 브랜치가 `main`인지 바로 확인하고, 작업 초반부터 `PR → 검사 통과 → Merge` 습관을 들여 브랜치가 갈라지지 않게 하겠습니다.
2. **`.gitignore`에 `.env`와 `secret.yaml`을 파일 생성 전에 먼저 등록하기**: 한 번 커밋된 파일은 기록에 남기 때문에 민감 파일을 만들기 전에 무시 목록부터 챙기겠습니다.
3. **주차별 `README.md` 정리와 `git tag`를 미루지 않고 바로 남기기**: 막혔던 증상과 해결 명령어를 그 자리에서 바로 적어 두면 나중에 14주차 프로젝트 문서와 시험 대비를 훨씬 수월하게 할 수 있습니다.

---

## 9. 3분 발표 대본 요약 (결과 30초 + 실패·느낀 점 2분 + 마무리 30초)

1. **[결과 보여주기 - 30초]** 안녕하세요, 202208175 이재원입니다. 6주차 Flask + Redis 방명록 앱을 Docker, Kubernetes, GitHub Actions, Argo CD 구조로 완성했습니다. 기본값 그대로 쓰지 않고 `ConfigMap`으로 제목(`이재원(202208175)의 DevOps 방명록`)과 파란 테마(`#2563eb`), `replicas: 3`, `NodePort: 30090`, `Project CI/CD` 배지를 적용해 minikube에서 실제 동작과 3개 Pod 분산까지 확인했습니다.
2. **[실패 극복 경험 - 1분 30초]** 가장 크게 배운 실패 경험은 네 가지입니다. 첫째, 2주차에 `hi` 브랜치에서 저장소를 만들어 `hi`와 `main`이 갈라지고 PR들이 미머지 상태가 되었는데, `git branch -a`와 PR diff 확인으로 위험한 삭제 PR(`ops/revert-scale`)을 걸러내며 `main`으로 통합했습니다. 둘째, GitHub Actions(`#46254757562`)에서 빌드는 통과하고 마지막 푸시만 막힌 `denied: permission_denied: write_package` 오류를 `Manage Actions access`에서 `Write` 권한을 연결해 `:e06edcd` 이미지 푸시까지 해결했습니다. 셋째, `secret.yaml` 노출을 `git rm --cached`와 `.gitignore`로 차단했고, minikube에서 `redis` 0개(`0/1 Running`)와 `livenessProbe` `/devops` 오타 패치(`RESTARTS 1`) 실험을 거쳐 `apply` 복구까지 직접 확인했습니다. 넷째, `ConfigMap`에서 `#2563eb`·`"6379"` YAML 따옴표 누락과 수정 후 `rollout restart` 미실행으로 새 설정이 안 뜨는 문제를 확인하고 반영했습니다.
3. **[느낀 점 & 마무리 - 1분]** 명령어를 외우는 것보다 "왜 설정을 이미지에서 분리하는지, 왜 PR과 자동 검사가 필요한지"를 장애와 복구를 통해 배웠습니다. 다시 시작한다면 첫날 기본 브랜치·`.gitignore`·브랜치 보호부터 먼저 설정하겠습니다. 감사합니다.

---

## 10. 발표 자료
- 발표 슬라이드: [202208175_이재원_DevOps_프로젝트_발표.pptx](202208175_이재원_DevOps_프로젝트_발표.pptx)
