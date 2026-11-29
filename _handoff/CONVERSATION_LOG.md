# DevOps 프로젝트 작업 대화 전체 기록

- **작성 시각**: 2026-11-29T20:16+09:00
- **원본 공개 저장소**: https://github.com/jaewonlee02/devops (미변경)
- **정리 완료 비공개 저장소**: https://github.com/jaewonlee02/devops-private (main)
- **총 기록 턴 수**: 23

---

## [User] (step 0 | 2026-11-29T05:24:16Z)

이 폴더를 보면 devops강의자료 1주차부터 14주차까지 다 있을거야 첨부파일들도 있고 전부 확인하고 빠짐없이 알려줘

---

## [Assistant] (step 24 | 2026-11-29T05:25:32Z)

폴더 내 모든 파일(PDF 13종 + 중복본 2종, ZIP 5종, YAML 3종, Python 2종) 목록과 첨부파일 내부 코드 확인을 마쳤습니다. 현재 나머지 강의 PDF 12종의 전체 슬라이드를 병렬로 읽고 있으며, 취합이 끝나는 대로 1~14주차 전체 내용과 첨부파일 상세 내역을 빠짐없이 정리해 드리겠습니다.

---

## [Assistant] (step 26 | 2026-11-29T05:27:19Z)

`DevOps_02`~`04` 분석이 완료되었습니다. 나머지 강의 PDF(`05`~`13`) 분석 결과를 기다리고 있습니다.

---

## [Assistant] (step 28 | 2026-11-29T05:27:29Z)

`DevOps_08`~`10` 분석이 완료되었습니다. 남은 `DevOps_05`~`07`과 `11`~`13` 분석 결과를 기다리고 있습니다.

---

## [Assistant] (step 36 | 2026-11-29T05:28:17Z)

[c:/Users/Public/devops](file:///c:/Users/Public/devops) 폴더 내 **총 25개 파일**(하위 폴더·숨김 파일 없음)을 전부 확인했습니다. 인하공업전문대학 컴퓨터정보공학과 **감형렬 교수님 2026-2학기 DevOps 강의** 자료이며, **고유 PDF 13종(총 761쪽)**, **중복 PDF 2개**, **ZIP 첨부파일 5종**, **개별 코드/YAML 파일 5종**으로 구성되어 있습니다.

---

## 1. 폴더 전체 현황 및 중요 특이사항

1. **1주차~14주차 구성과 PDF 번호의 차이**
   - 강의자료 파일 번호는 `01`~`13`이지만, 실제 수업 주차는 **1주차~14주차 전체**에 대응합니다.
     - **1주차**: 오리엔테이션 (별도 PDF 없음 — `01`번 자료에서 확인)
     - **4주차**: 자료 2편 (`03. 자동화와 협업` + `04. 네트워크`)
     - **8주차**: 중간고사 주간 (별도 PDF 없음 — `07`이 7주차, `08`이 9주차)
     - **10주차**: 자료 2편 (`09. 쿠버네티스 배포와 서비스` + `10. 왜 굳이`)
     - **14주차**: 개인 프로젝트 발표 주간 (별도 PDF 없음 — `11`번 자료 55쪽 공지)
2. **중복 PDF 2개 (SHA-256 해시 100% 동일)**
   - [DevOps_01_실습_환경_구축과_버전_관리_기초 (1).pdf](file:///c:/Users/Public/devops/DevOps_01_실습_환경_구축과_버전_관리_기초%20(1).pdf) = [DevOps_01_실습_환경_구축과_버전_관리_기초.pdf](file:///c:/Users/Public/devops/DevOps_01_실습_환경_구축과_버전_관리_기초.pdf)
   - [DevOps_02_셸_스크립팅 (1).pdf](file:///c:/Users/Public/devops/DevOps_02_셸_스크립팅%20(1).pdf) = [DevOps_02_셸_스크립팅.pdf](file:///c:/Users/Public/devops/DevOps_02_셸_스크립팅.pdf)
3. **슬라이드 내 언급되었으나 폴더에 없는 첨부파일 1개**
   - `04. 네트워크`(22쪽)에서 LMS 다운로드 대상으로 언급된 간이 웹서버용 `index.html`은 현재 폴더에 없습니다.
4. **주요 공통 링크**
   - GitHub 레포 제출 시트: https://nearykam.com/devops/repos
   - 주차별 퀴즈: `https://nearykam.com/devops/quiz/{01,02,03,04,05,06,07,09,10,11,12}` (08, 13, 14는 별도 퀴즈 없음)

---

## 2. 1주차~14주차 전체 매핑표

| 주차 | 강의자료 PDF | 쪽수 | 대응 첨부파일 | 핵심 주제 | 퀴즈 링크 |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **1주차** | *(없음 — 오리엔테이션)* | - | - | 과목 OT | `quiz/01` (2주차에 풀이) |
| **2주차** | [DevOps_01_실습_환경_구축과_버전_관리_기초.pdf](file:///c:/Users/Public/devops/DevOps_01_실습_환경_구축과_버전_관리_기초.pdf) | 88 | - | 가상화, WSL2/Ubuntu, 리눅스 기본, Git/GitHub | `quiz/01` |
| **3주차** | [DevOps_02_셸_스크립팅.pdf](file:///c:/Users/Public/devops/DevOps_02_셸_스크립팅.pdf) | 56 | [chat.py](file:///c:/Users/Public/devops/chat.py) | Ollama+Qwen3 로컬 AI, 셸 스크립트 기초·권한·환경변수·조건문 | `quiz/02` |
| **4주차 (1)** | [DevOps_03_자동화와_협업.pdf](file:///c:/Users/Public/devops/DevOps_03_자동화와_협업.pdf) | 47 | [03_자동화와_협업_코드.zip](file:///c:/Users/Public/devops/03_자동화와_협업_코드.zip) | 경로, `find`/`grep`/파이프, 프로세스·백업, Git PR·Conflict·브랜치 보호 | `quiz/03` |
| **4주차 (2)** | [DevOps_04_네트워크.pdf](file:///c:/Users/Public/devops/DevOps_04_네트워크.pdf) | 30 | *(강의 내 `index.html` 언급, 폴더엔 없음)* | IP/NAT/포트/DNS/HTTP, `ip`/`ping`/`dig`/`curl`/`ss`, 포트 충돌 | - |
| **5주차** | [DevOps_05_도커.pdf](file:///c:/Users/Public/devops/DevOps_05_도커.pdf) | 67 | [test.py](file:///c:/Users/Public/devops/test.py) | VM vs 컨테이너, Docker Desktop, `docker` 명령어, GitHub Issue 워크플로 | `quiz/04` |
| **6주차** | [DevOps_06_도커파일.pdf](file:///c:/Users/Public/devops/DevOps_06_도커파일.pdf) | 48 | [guestbook.zip](file:///c:/Users/Public/devops/guestbook.zip) | Dockerfile 7대 명령어, 레이어 캐시, `ghcr.io`/Docker Hub 배포, `buildx` | `quiz/05` |
| **7주차** | [DevOps_07_도커_컴포즈.pdf](file:///c:/Users/Public/devops/DevOps_07_도커_컴포즈.pdf) | 62 | [guestbook-week07.zip](file:///c:/Users/Public/devops/guestbook-week07.zip) | `compose.yaml`, Redis/볼륨, `.env`, `healthcheck`, `scale`+Nginx, Docker AI | `quiz/06` |
| **8주차** | *(없음 — 중간고사 기간)* | - | - | 중간고사 | - |
| **9주차** | [DevOps_08_쿠버네티스.pdf](file:///c:/Users/Public/devops/DevOps_08_쿠버네티스.pdf) | 71 | - | `kubectl`/`minikube`/`kind`, 선언형·조정 루프, 아키텍처, Pod·Deployment 자가치유 | `quiz/07` |
| **10주차 (1)** | [DevOps_09_쿠버네티스_배포와_서비스.pdf](file:///c:/Users/Public/devops/DevOps_09_쿠버네티스_배포와_서비스.pdf) | 64 | [deployment.yaml](file:///c:/Users/Public/devops/deployment.yaml), [service.yaml](file:///c:/Users/Public/devops/service.yaml) | Deployment/ReplicaSet/Pod, Label·Selector, Service(NodePort), 롤링 업데이트·롤백 | `quiz/09` |
| **10주차 (2)** | [DevOps_10_왜_굳이.pdf](file:///c:/Users/Public/devops/DevOps_10_왜_굳이.pdf) | 18 | - | 도구 선택 기준 정리(WSL/Git/Docker/Compose/K8s), AI 시대 CLI의 의미 | - |
| **11주차** | [DevOps_11_쿠버네티스_설정과_상태_점검.pdf](file:///c:/Users/Public/devops/DevOps_11_쿠버네티스_설정과_상태_점검.pdf) | 64 | [week11.zip](file:///c:/Users/Public/devops/week11.zip) | ConfigMap/Secret(base64), Redis 연동, `resources`, Liveness/Readiness Probe, 트러블슈팅 | `quiz/10` |
| **12주차** | [DevOps_12_깃허브_액션.pdf](file:///c:/Users/Public/devops/DevOps_12_깃허브_액션.pdf) | 77 | [week12.zip](file:///c:/Users/Public/devops/week12.zip) | CI/CD, GitHub Actions(`ruff` 린트·`unittest`·멀티아키텍처 GHCR 푸시), 브랜치 보호 | `quiz/11` |
| **13주차** | [DevOps_13_깃옵스.pdf](file:///c:/Users/Public/devops/DevOps_13_깃옵스.pdf) | 69 | [argocd-application.yaml](file:///c:/Users/Public/devops/argocd-application.yaml) | GitOps(Push vs Pull), Argo CD(`prune`/`selfHeal`), 배포 전략 4종+A/B, Prometheus/Grafana | `quiz/12` |
| **14주차** | *(없음 — 개인 프로젝트 발표)* | - | - | 방명록 전체 파이프라인 완주 발표 (3분 내외, `project/README.md`) | - |

---

## 3. 주차별 강의 내용 상세 정리

### 2주차 — [DevOps_01_실습_환경_구축과_버전_관리_기초.pdf](file:///c:/Users/Public/devops/DevOps_01_실습_환경_구축과_버전_관리_기초.pdf) (88쪽)
- **가상화 기초**: 서버(HW/SW 이중 의미), Client-Request-Response, 베어메탈 vs 하이퍼바이저(Host/Guest OS, 커널 독립, 오버헤드 큼) vs 컨테이너(호스트 OS 커널 공유, `namespace` 격리 + `cgroups` 자원 제어), BIOS 가상화(VT-x) 확인.
- **실습 환경 구축**: Windows PowerShell 관리자 권한으로 `wsl --install`, `wsl -l -v`, `wsl --install -d Ubuntu-24.04`, `wsl --set-default`, `wsl --set-version ... 2`, 학교 PC 공용 계정 분리(`sudo adduser`, `wsl -u`, `su -`), `~/devops` 작업 공간 생성, `apt`(Ubuntu) / Homebrew(macOS).
- **리눅스 기본 명령어**: `pwd`, `ls -la`, 권한 10자리 해석(`r=4, w=2, x=1`, `chmod 755/+x`), `cd`(`~`, `..`, `-`), `mkdir`/`rmdir`, `touch`, `echo` + `>`/`>>`, `cat`/`less`/`head`/`tail -f`, `cp`/`mv`/`rm`(`rm -rf` 주의), `whoami`/`id`/`uname -a`/`df -h`/`free -h`/`history`(`!!`, `!ls`, `!103`), `nano`(`^O`, `^X`, `^K`, `^U`).
- **Git & GitHub**: `git config`, `git init -b main`, `git status`, `git add`(staging area), `git commit -m`, `git log --oneline --all --graph`, `git switch -d <해시>` / `-c <브랜치>`, `git diff`, `gh auth login`, `gh repo create devops --public --source=. --remote=origin --push`, 공용 PC `gh auth logout`, `git clone`.
- **과제/제출**: `~/devops/README.md`(학기 목차) + `~/devops/week02/README.md` 작성·푸시 및 https://nearykam.com/devops/repos 에 레포 주소 등록.

### 3주차 — [DevOps_02_셸_스크립팅.pdf](file:///c:/Users/Public/devops/DevOps_02_셸_스크립팅.pdf) (56쪽)
- **자동화 동기 & 실행 오류 해결**: `Permission denied` → `chmod u+x`, `Command not found` → `PATH` 탐색 구조 때문에 `./start.sh`로 실행.
- **로컬 AI 서비스 (Ollama + Qwen3)**: Ubuntu 터미널에서 `curl -fsSL https://ollama.com/install.sh | sh`, `ollama pull qwen3:0.6b`(약 523MB, `b`=Billion 파라미터 수), `/api/generate`(`think: false`, `stream: false`) `curl` 점검, [chat.py](file:///c:/Users/Public/devops/chat.py)(표준 라이브러리 웹앱, `localhost:8000` → Ollama `127.0.0.1:11434`) 실행 및 `qwen3:1.7b` 변경 체험.
- **셸 스크립트 핵심 문법**:
  - `#!/bin/bash` (shebang; 파이썬은 `#!/usr/bin/env python3`)
  - `cd "$(dirname "$0")" || exit 1` (특수 변수 `$0`, `$1`, `$#`, `$@`, `$?`, 명령 치환 `$(...)`, 종료코드 `0`=성공, 단락 평가 `||`)
  - `exec python3 chat.py` (프로세스 대체·PID 유지)
  - `export MODEL="qwen3:0.6b"` / `WEB_PORT="8080"` 및 Heredoc(`cat > file << 'EOF'` vs 따옴표 없는 `EOF` 변수 치환 차이)
  - 조건문과 리다이렉션: `if ! command -v python3 >/dev/null 2>&1; then echo "..." >&2; exit 1; fi` (FD `0/1/2`, `>/dev/null 2>&1` 순서 중요, `uname = Darwin` OS 분기).
- **과제**: `~/devops/week03/qwen-web/`에 `chat.py`, `start.sh`, `start_with_export*.sh`, `README.md` 작성 (모델 파일은 GitHub push 금지).

### 4주차 (1) — [DevOps_03_자동화와_협업.pdf](file:///c:/Users/Public/devops/DevOps_03_자동화와_협업.pdf) (47쪽)
- **경로·탐색·파이프**: 리눅스 주요 디렉터리(`/home`, `/etc`, `/var/log`, `/tmp`, `/usr/bin`), 절대/상대 경로, `find . -type f -name "*.sh"`, `grep` (`-R`, `-n`, `-i`, `-c`, `-v`), `|`(stdout→stdin 연결), `wc -l`, `head`/`tail`.
- **셸 스크립트 심화**: 변수(`=` 공백 금지), 인자·조건문(`[ -z ]`, `[ -f ]`, `[ -d ]`, `-eq`/`-ne`/`-gt`/`-lt`/`-ge`/`-le`, 대괄호 공백 필수), `for` 반복문.
- **프로세스와 백업**: `tree`, `jq`, `htop`, 프로그램 vs 프로세스, `ps aux`, `&`/`jobs`, `kill` 시그널(`SIGTERM 15` vs `SIGKILL 9` vs `SIGINT 2`). `backup.sh`로 `tar -czf`/`-tzf`/`-xzf -C` 백업·복원 및 `diff -rq` 검증, `.gitignore`(`git rm --cached`).
- **Git/GitHub 협업 & 충돌 해결**: 브랜치 명명(`feature/`, `fix/`, `docs/`) → 커밋·푸시 → `gh pr create` → `gh pr merge --squash --delete-branch` → `git pull --ff-only`. 의도적 Conflict 생성 후 `git fetch origin` + `git merge origin/main` → 마커(`<<<<<<<`, `=======`, `>>>>>>>`) 제거 → 커밋·푸시·머지. Merge 옵션(`--merge`/`--squash`/`--rebase`) 비교 및 **Rulesets / Branch Protection API**로 `main` 직접 push 차단.

### 4주차 (2) — [DevOps_04_네트워크.pdf](file:///c:/Users/Public/devops/DevOps_04_네트워크.pdf) (30쪽)
- **네트워크 기초**: 공인 IP vs 사설 IP(`192.168.x.x`, `10.x.x.x`, `172.16~31.x.x`), `127.0.0.1`(`localhost`), NAT(공유기), 포트(`0~65535`, 주요 포트 `22/80/443/3306/6379/5000/8080`, 도커 `-p 호스트:컨테이너` 예고), TCP/IP 4계층, TCP(등기우편) vs UDP(빠른우편).
- **진단 명령어**: DNS(`dig`, `dig +short`, `nslookup`, `/etc/hosts`), IP 확인(`ip addr`, `hostname -I`, `curl ifconfig.me`), 연결 확인(`ping -c 4`, ICMP 차단 주의), HTTP 요청(`curl -I`, `-s`, `-o`, `jq`, 상태코드 `200/400/404/500/503`), 포트 대기 확인(`ss -tlnp`, macOS `lsof`).
- **간이 웹 서버 & 포트 충돌**: `python3 -m http.server 8080`, `127.0.0.1` vs `0.0.0.0`, 동일 포트 중복 실행 시 `OSError: [Errno 98] Address already in use` 발생 → 다른 포트 사용 또는 `ss -tlnp`로 PID 찾아 `kill` / `pkill -f "http.server"`, 방화벽 개념.

### 5주차 — [DevOps_05_도커.pdf](file:///c:/Users/Public/devops/DevOps_05_도커.pdf) (67쪽)
- **도커 개념**: "내 컴퓨터에서는 되는데요?" 해결, Docker 구성요소(Dockerfile→Image→Container, Registry), Client-Server(`docker` → `dockerd`), VM vs 컨테이너(`namespace` 시야 격리 + `cgroup` 자원 제한, Windows WSL2 / macOS Linux VM 커널 공유 주의), 이미지(붕어빵 틀, 읽기 전용) vs 컨테이너(인스턴스, 쓰기 계층 휘발성).
- **설치 & 실습**: Docker Desktop 설치(Windows **WSL Integration** 필수, `docker.sock` 권한 오류 시 `wsl --shutdown`), `docker run -d -p 8080:80 --name web nginx`, `ps -a`, `images`, `logs -f`, `stop`/`start`/`restart`/`rm -f`, `exec -it web bash`(컨테이너 내부 `exit`와 셸 `exec` 차이), `-e` 환경변수, `--rm` 일회용 컨테이너, [test.py](file:///c:/Users/Public/devops/test.py)(`match-case`)를 `-v "$PWD:/app" -w /app`로 `python:3.9-slim`(실패) vs `python:3.12-slim`(성공) 비교.
- **GitHub Issue 기반 실습 과제**: Issue 생성 → `docs/issue-N-docker-start` 브랜치(`git stash` 참고) → `nginx1/2/3`(8091~8093) 개별 `index.html` 수정·캡처·`week05/README.md` 기록 → PR 본문에 `Close #N` 작성 → Squash Merge 시 Issue 자동 닫힘 확인.

### 6주차 — [DevOps_06_도커파일.pdf](file:///c:/Users/Public/devops/DevOps_06_도커파일.pdf) (48쪽)
- **Dockerfile 7대 명령어 & IaC**: `FROM`, `WORKDIR`, `COPY`, `RUN`(빌드 시 실행) vs `CMD`(컨테이너 시작 시 실행), `ENV`, `EXPOSE`(문서화일 뿐 실제 포트 개방은 `-p`), `USER appuser`(보안).
- **레이어 캐시 & 설정 우선순위**:
  - 레이어 캐시: 변경된 줄 아래는 전부 재빌드 → `requirements.txt` 먼저 `COPY`/`RUN pip install` 후 전체 코드 `COPY . .` (`Dockerfile.bad`와 대조).
  - 환경변수 우선순위: **코드 기본값(`app.py`) < `Dockerfile ENV` < `docker run -e`**.
- **이미지 배포 & 멀티 아키텍처**: [guestbook.zip](file:///c:/Users/Public/devops/guestbook.zip)을 `~/devops/guestbook/`에 풀고 학기 끝까지 누적 사용(주차별 복사 금지). `docker build -t guestbook:v1 .`, `gh auth token | docker login ghcr.io ...`, `docker tag`/`push`, **GitHub Packages Public 전환**, 친구 이미지 교환 실행, `docker buildx build --platform linux/amd64,linux/arm64 ... --push .`, Docker Hub 배포, `Dockerfile.multistage` 용량 비교.
- **과제**: 방명록 V2 커스터마이징, 친구 이미지 기반 `Dockerfile.custom` 작성(`docker history` 확인), 우선순위 검증, `week06/README.md` 작성 + `git tag week06` 푸시.

### 7주차 — [DevOps_07_도커_컴포즈.pdf](file:///c:/Users/Public/devops/DevOps_07_도커_컴포즈.pdf) (62쪽)
- **컴포즈 핵심 개념**: 컨테이너 하나 = 역할 하나(Single Responsibility), 오케스트라 비유, `compose.yaml` 구조, 도커 내부 DNS(`REDIS_HOST: "redis"`), 볼륨(`down` 볼륨 유지 vs `down -v` 데이터 삭제 경고), `ports:` 미지정으로 Redis 외부 격리.
- **컴포즈 다듬기 4단계**:
  1. `.env` 비밀번호 분리 (`${REDIS_PASSWORD:?비밀번호 설정 필요}`, `.env`는 `.gitignore`·`.dockerignore` 제외, `.env.example`만 커밋)
  2. `healthcheck` + `depends_on.condition: service_healthy` (`/readyz`, `redis-cli ping`)
  3. `--scale web=3` + Nginx 리버스 프록시(`nginx.conf`: `resolver 127.0.0.11 valid=5s` + `set $backend http://web:5000;` 변수 사용 필수)
  4. `docker compose config --quiet` 사전 검사 & `develop.watch`(`action: rebuild`) 자동 재빌드
- **Docker AI 기능 소개**: Docker Desktop **Gordon**(`docker ai`), **Docker Model Runner**(`docker model pull/run`), **Docker Agent**(`agent.yaml` + `docker agent run --safety strict`, API 키 작성 금지 및 `shell` 도구 승인 주의).
- **한계 & 과제**: 단일 호스트 한계(수동 stop 시 `--scale` 자동 복구 안 됨 → Kubernetes 예고). `week07/README.md` 작성 및 `git tag week07` 푸시.

### 9주차 — [DevOps_08_쿠버네티스.pdf](file:///c:/Users/Public/devops/DevOps_08_쿠버네티스.pdf) (71쪽)
- **설치**: `kubectl`(리모컨) + `minikube --driver=docker`(집 TV, Docker 안의 노드 컨테이너) 또는 `kind`(대체)/`Killercoda`(브라우저 우회).
- **핵심 개념**: 컴포즈(1대) vs K8s(다중 노드 오케스트레이션), **선언형 vs 명령형**, **조정 루프(Reconciliation Loop: 관찰→비교→조치, Desired vs Actual State)**, 클러스터 아키텍처(Control Plane: `API Server`, `etcd`, `Scheduler`, `Controller` / Worker Node: `kubelet`, `Pod`), `Pod`와 `Namespace`(`default`, `kube-system`, `-n`, `-A`), `kubectl config current-context`.
- **실습 3단계**:
  1. 첫 Pod (`kubectl run`, `get -w`, `describe` Events 아래부터 읽기, `logs`, `exec -it -- bash`, `port-forward`)
  2. Deployment 자가 치유 (`kubectl create deployment --replicas=3`, Pod 삭제 시 새 Pod 생성, `Deployment → ReplicaSet → Pod` 계층, `scale`)
  3. 내 방명록 이미지(`ghcr.io/.../guestbook:v1`) 배포 (`ImagePullBackOff` 시 `minikube image load` 우회) → Pod 삭제 시 `port-forward` 끊김·메모리 소실 발견(Service 필요성).
- **현장 K8s & 과제**: 관리형(EKS/GKE/AKS), dev/staging/prod 멀티 클러스터, `alias k=kubectl` 자동완성, 장애 대응 6단계(**롤백 최우선 → 원인 분석 → 비난 없는 회고**), `week09/README.md` + `git tag week09`.

### 10주차 (1) — [DevOps_09_쿠버네티스_배포와_서비스.pdf](file:///c:/Users/Public/devops/DevOps_09_쿠버네티스_배포와_서비스.pdf) (64쪽)
- **핵심 오브젝트 & YAML**: YAML 4대 필드(`apiVersion`, `kind`, `metadata`, `spec`), `template`(붕어빵 틀), **Label/Selector 세 곳 일치 규칙**(`Deployment spec.selector.matchLabels` = `template.metadata.labels` = `Service spec.selector`), Service 타입(`ClusterIP`, `NodePort 30000~32767`, `LoadBalancer`), 3개 포트 흐름(`nodePort:30080 → port:80 → targetPort:5000`), 내부 DNS(`guestbook.default.svc.cluster.local`).
- **실습 1 (YAML 배포)**: [deployment.yaml](file:///c:/Users/Public/devops/deployment.yaml) + [service.yaml](file:///c:/Users/Public/devops/service.yaml) 작성, `--dry-run=server` 검사, `kubectl apply -f` 멱등성(`create`와 비교), `describe svc`의 `Endpoints` 확인, `minikube service guestbook` 접속.
- **실습 2 (스케일·롤링 업데이트·롤백)**: `--replicas=4` 후 `busybox`로 10회 로드밸런싱 확인 → `v2` 이미지 빌드·푸시 후 4개 터미널 동시 관찰로 `kubectl set image` 무중단 롤링 업데이트(새 ReplicaSet 생성, 구 RS `0/0/0` 유지) → `rollout history` / `rollout undo` / `annotate change-cause` (`git revert` vs `git reset` 비교).
- **과제**: `week10/README.md` 작성 + `git tag week10`. 다음 주 고민거리 3가지(비밀번호 노출, 글 사라짐, 앱 먹통 감지).

### 10주차 (2) — [DevOps_10_왜_굳이.pdf](file:///c:/Users/Public/devops/DevOps_10_왜_굳이.pdf) (18쪽)
- **핵심 메시지**: 도구 암기보다 **"어떤 문제를 해결하는가"**가 본질. 배포는 도커를 쓰는 게 아니라 사용자가 서비스를 쓰게 하는 것.
- **상황별 선택 가이드**: 혼자 간단 실습(Python 직접 실행) → 환경 재현(Docker) → 웹+Redis 다중 서비스(Compose) → 다중 복제본·복구(K8s). 작은 프로젝트에서는 K8s를 안 쓰는 게 합리적일 수 있음.
- **AI 시대 CLI의 중요성**: AI 에이전트가 CLI/API로 작업을 수행하는 시대에도 결과를 검토·수정하려면 명령어의 의미와 동작을 이해해야 함.

### 11주차 — [DevOps_11_쿠버네티스_설정과_상태_점검.pdf](file:///c:/Users/Public/devops/DevOps_11_쿠버네티스_설정과_상태_점검.pdf) (64쪽)
- **설정 분리 & 무상태(Stateless)**: *Build once, run anywhere*, 12-Factor App Config 원칙, 설정 확정 시점 6단계 비교, `ConfigMap`(`data:` 사용, 숫자·`#` 따옴표 필수) vs `Secret`(**암호화가 아닌 base64 인코딩**, `echo -n` 줄바꿈 주의; 인코딩 vs 암호화 vs 해시 비교; 실제 보안은 RBAC + etcd 암호화 + 외부 비밀 관리). 주입 방식 2가지(`envFrom` vs `env.valueFrom.secretKeyRef`), 변경 시 `rollout restart` 필요.
- **Redis 연동 & 자원 제한**: `redis.yaml`(Deployment + `ClusterIP` Service), `resources.requests`/`limits`(메모리 초과 시 **OOM Kill**, CPU 초과 시 **Throttling**, 단위 `m`/`Mi`).
- **상태 점검(Probe)**:
  - `livenessProbe`(`/healthz`): 실패 시 컨테이너 **재시작** (`kubectl patch`로 `/devops` 오타 실험 → `RESTARTS` 증가 / `CrashLoopBackOff`)
  - `readinessProbe`(`/readyz`): 실패 시 **트래픽만 차단** (`redis` replicas=0 실험 → `Running 0/1`, `endpointslices ready: false`)
  - 롤링 업데이트 시 새 Pod가 `/readyz` 통과해야 옛 Pod 종료.
- **트러블슈팅 3단 루틴**: `kubectl get pods` → `kubectl describe pod` (맨 아래 Events) → `kubectl logs (--previous)`. AI 질문 전 Secret 제거 필수.
- **과제 & 프로젝트 공지**: `secret.yaml` `.gitignore` 처리 + `secret.yaml.example` 생성, `week11/README.md` + `git tag week11`, **14주차 개인 프로젝트 발표 안내**.

### 12주차 — [DevOps_12_깃허브_액션.pdf](file:///c:/Users/Public/devops/DevOps_12_깃허브_액션.pdf) (77쪽)
- **CI/CD 이론**: CI(지속적 통합) vs CD(Continuous Delivery / Deployment), GitHub Actions 구조(`workflow`, `on` trigger, `job`, `step` `uses`/`run`, `runner`), 성공 기준=**종료 코드 `0`**, 표현식 문법 비교(Compose `${VAR}` / K8s `$(VAR)` / Actions `${{ }}`), `compileall` vs `ruff` 린트(`--select=E9,F`), `latest` 위험성과 **짧은 커밋 SHA 태깅**, `secrets.GITHUB_TOKEN`으로 `ghcr.io` 자동 인증(GHCR 패키지 Actions Write 권한 연결 필수).
- **실습 1 (첫 워크플로)**: `guestbook/tests/test_app.py`(`unittest`로 `/healthz`, `/add`→`/api/entries` 테스트) + `.github/workflows/build.yml` 작성(체크아웃 → Python 3.12 → `ruff` 린트 → `unittest` → QEMU/Buildx → main push 시에만 GHCR 로그인 및 `amd64/arm64` 푸시). `gh run list/watch/view --log-failed/rerun` CLI 활용.
- **실습 2 (빨간X → 초록✓ & 브랜치 보호)**: 문법 오류(`def broken(:`) → 린트 오타(`APP_TITL`, `F821`) → 테스트 실패(`healthz` 500) 3단계 차단 실험. Rulesets 또는 Classic 규칙으로 `main`에 **PR 필수 + `build` 상태 검사 통과 필수** 적용 → 깨진 PR 머지 버튼 비활성화 확인.
- **과제**: 브랜치 보호 적용 후 `week12-report` 브랜치→PR→머지 후 **`main`에 `git tag week12`** 부여.

### 13주차 — [DevOps_13_깃옵스.pdf](file:///c:/Users/Public/devops/DevOps_13_깃옵스.pdf) (69쪽)
- **GitOps & Argo CD**: Push 방식 vs Pull 방식(최소 권한, 방화벽 친화, Git = Single Source of Truth), Drift / Sync / Prune / Self-heal. `argocd` 네임스페이스 설치(`--server-side --force-conflicts`), `https://localhost:8443` 접속, 저장소 루트에 [argocd-application.yaml](file:///c:/Users/Public/devops/argocd-application.yaml) 적용.
  - **5가지 실습**: ① Git에서 `replicas: 2→4` 스케일링, ② 수동 `kubectl scale 10` → `selfHeal` 자동 원복, ③ `git revert` 롤백(`selfHeal` 환경에서 `rollout undo` 무효), ④ `hello.yaml` 추가·삭제 `prune: true` 검증, ⑤ `index.html` 수정 → CI 이미지 생성 → `deployment.yaml` 태그 PR → Argo CD 자동 롤링 업데이트 완주.
  - 상태 해석: **`Synced + Degraded`** = Git대로 배포했으나 Git 내용 자체(예: 태그 오타)가 잘못됨.
- **배포 전략 4종 + A/B 테스트**: `Recreate`(중단 발생), `RollingUpdate`(기본), `Blue/Green`(Service selector 전환, 즉시 롤백, 자원 2배), `Canary`(일부 트래픽만 신버전 검증), `A/B 테스트`(비즈니스 지표 실험).
- **모니터링(Observability)**: 3대 요소 **메트릭(Prometheus, Pull 수집)** / **로그(Loki·ELK)** / **트레이스(Jaeger)**, 골든 시그널(지연·트래픽·에러·포화), `minikube addons enable metrics-server` + `kubectl top`, Helm으로 `kube-prometheus-stack` 설치 → Grafana(`localhost:3000`) 대시보드 확인 + `busybox` 무한 부하 테스트(`kubectl delete pod load` 정리 필수), 알림 원칙.

---

## 4. 첨부파일 10종(ZIP 5종 + 개별 파일 5종) 상세 해부

### A. ZIP 압축파일 5종

1. **[03_자동화와_협업_코드.zip](file:///c:/Users/Public/devops/03_자동화와_협업_코드.zip)** *(4주차 `03. 자동화와 협업` 실습 코드)*
   - `backup.sh`: 인자(기본값 `test`) 디렉터리를 `backups/${TODAY}_$$.tar.gz`로 압축하고 크기(`du -sh`)와 백업 목록을 출력하는 백업 스크립트.
   - `test/check.sh`: 인자가 파일(`-f`), 디렉터리(`-d`), 없음인지 판별.
   - `test/greet.sh`: 인자 개수(`$#`) 확인 후 인사 출력.
   - `test/var.sh`: 변수와 `$(date +%Y%m%d)` 명령 치환 예제.
   - `test/server.log`: 8줄 샘플 로그(`INFO` 3, `WARN` 2, `ERROR` 3) — `grep`/파이프 실습용.

2. **[guestbook.zip](file:///c:/Users/Public/devops/guestbook.zip)** *(6주차 `06. 도커파일` 기본 방명록 앱)*
   - `guestbook/app.py`: Flask 방명록 웹앱. `REDIS_HOST` 유무에 따라 **Redis 모드 / Memory 모드** 자동 전환. 엔드포인트 `/`, `/add`(POST), `/api/entries`, `/healthz`(항상 200), `/readyz`(Redis 미연결 시 503). 환경변수 `APP_TITLE`, `THEME_COLOR`, `PORT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` 지원.
   - `guestbook/requirements.txt`: `Flask==3.0.3`, `redis==5.0.7`.
   - `guestbook/templates/index.html`: 저장소 모드(`Redis`/`Memory`), `Pod/Host` 호스트명, 방문자 수, 방명록 입력/목록 UI.
   - `guestbook/Dockerfile`: `python:3.12-slim` 기반, 레이어 캐시 최적화 순서, `USER appuser`, `ENV APP_TITLE="InhaTC DevOps 방명록" THEME_COLOR="#0054A6"`, `EXPOSE 5000`, `CMD ["python", "app.py"]` (상단에 학생 주석 과제 포함).
   - `guestbook/Dockerfile.multistage`: `builder` 스테이지 분리 심화 예제.
   - `guestbook/.dockerignore`: `__pycache__/`, `.git/`, `.github/`, `k8s/`, `venv/`, `compose.yaml`, `.env` 등 제외.
   - `guestbook/README.md`: Docker / `ghcr.io` / `buildx` / Compose 실행 안내 및 엔드포인트·환경변수 명세.

3. **[guestbook-week07.zip](file:///c:/Users/Public/devops/guestbook-week07.zip)** *(7주차 `07. 도커 컴포즈` 확장본)*
   - 위 `guestbook.zip`의 모든 파일에 **4개 파일이 추가**된 완성본입니다:
     - `guestbook/compose.yaml`: `nginx`(8080:80) + `web`(expose 5000, `healthcheck` `/readyz`, `develop.watch` rebuild) + `redis`(`redis:7-alpine`, `--requirepass`, `--appendonly yes`, `redis-data` 볼륨, `REDISCLI_AUTH` 기반 `healthcheck`).
     - `guestbook/nginx.conf`: 도커 내부 DNS `resolver 127.0.0.11 valid=5s` + `set $backend http://web:5000;` 리버스 프록시 설정.
     - `guestbook/.env.example`: `REDIS_PASSWORD=비밀번호`.
     - `guestbook/agent.yaml`: Docker Agent 시연 설정(`model: dmr/ai/qwen3`, 삭제 명령 금지 instruction, `shell`/`think` toolsets).

4. **[week11.zip](file:///c:/Users/Public/devops/week11.zip)** *(11주차 K8s 매니페스트 4종)*
   - `configmap.yaml`: `guestbook-config` (`APP_TITLE: "방명록 (k8s)"`, `THEME_COLOR: "#16a34a"`, `REDIS_HOST: "redis"`, `REDIS_PORT: "6379"`).
   - `secret.yaml`: `guestbook-secret` (`Opaque`, `stringData.REDIS_PASSWORD: "devops1234"`).
   - `redis.yaml`: `redis` Deployment(`secretKeyRef`로 비밀번호 주입) + `ClusterIP` Service(6379).
   - `deployment.yaml`: `guestbook` Deployment(`replicas: 2`, 이미지 `ghcr.io/makyraen/inhatc-devops-guestbook:v1`, `envFrom`으로 ConfigMap/Secret 주입, `resources` requests 64Mi/100m · limits 128Mi/500m, `livenessProbe` `/healthz` + `readinessProbe` `/readyz`).

5. **[week12.zip](file:///c:/Users/Public/devops/week12.zip)** *(12주차 CI 파이프라인 및 테스트)*
   - `build.yml`: GitHub Actions 워크플로(`push` main `guestbook/**` / `pull_request` main / `workflow_dispatch`). `checkout@v7` → `setup-python@v7`(3.12) → `ruff check . --select=E9,F` → `unittest` → QEMU/Buildx → main push 시에만 `ghcr.io` 로그인·짧은 SHA+`latest` 태깅·`linux/amd64,linux/arm64` 푸시.
   - `test_app.py`: `GuestbookTest` 단위 테스트(`test_health`: `/healthz` 200 ok, `test_add_and_read`: `/add` 302 후 `/api/entries` 1건 검증).

### B. 개별 파일 5종

1. **[chat.py](file:///c:/Users/Public/devops/chat.py)** *(3주차)*: 파이썬 표준 라이브러리(`http.server`, `urllib.request`)만으로 구현한 로컬 AI 웹 UI. `MODEL`(기본 `qwen3:0.6b`), `WEB_PORT`(기본 `8000`), `APP_NAME`(기본 `Qwen Web`) 환경변수를 읽어 `http://127.0.0.1:11434/api/generate`에 요청 전송.
2. **[test.py](file:///c:/Users/Public/devops/test.py)** *(5주차)*: Python 3.10+ `match-case` 문법 8줄 예제 (`python:3.9-slim` SyntaxError vs `python:3.12-slim` `"two"` 출력 비교용).
3. **[deployment.yaml](file:///c:/Users/Public/devops/deployment.yaml)** *(10주차 기본형)*: `replicas: 2`, `image: ghcr.io/내아이디/guestbook:v1`, `containerPort: 5000` (11주차 `week11.zip/deployment.yaml`에는 여기에 `envFrom`·`resources`·`probe`가 추가됨).
4. **[service.yaml](file:///c:/Users/Public/devops/service.yaml)** *(10주차)*: `guestbook` Service (`type: NodePort`, `selector: app: guestbook`, `port: 80 → targetPort: 5000`, `nodePort: 30080`).
5. **[argocd-application.yaml](file:///c:/Users/Public/devops/argocd-application.yaml)** *(13주차)*: Argo CD `Application`(`name: guestbook`, `namespace: argocd`, `repoURL: https://github.com/내아이디/devops.git`, `path: guestbook/k8s`, `automated: prune: true, selfHeal: true`).

---

## 5. 14주차 개인 프로젝트 & 기말고사 핵심 요약

- **14주차 개인 프로젝트 발표 (`11`번 51~55쪽, `13`번 59~61쪽)**
  - **일정**: **C반 11/30, A반 12/2, B반 12/3** (개인별 3분 내외)
  - **내용**: 6주차 방명록 앱으로 Docker → Compose → K8s → GitHub Actions → Argo CD 파이프라인 완주 후 `~/devops/project/README.md` 작성·푸시 (아키텍처, 기술 스택, 복붙 가능한 실행 명령, 배포 절차, ConfigMap/Secret 설정, 본인 커스터마이징 항목, **실패담 1~3개**: `증상 → 확인 → 원인 → 조치 → 결과`).
- **슬라이드 내 명시된 기말 종합 평가 대비 포인트**
  - **9주차**: `kubectl run` vs `kubectl create deployment` 자가 치유 차이, `ImagePullBackOff` 진단(`describe pod` Events).
  - **11주차**: YAML 오류 3곳 찾기(`configMapRef` 이름 오타, ConfigMap 숫자 따옴표 누락, `readinessProbe` 포트 불일치), `0/1 Running` + `503` 원인 및 다음 명령(`kubectl logs`, `kubectl get svc`).
  - **13주차**: Argo CD `Application` 해석(`selfHeal` 원복, `prune` 누락 시 리소스 잔존, `automated` 삭제 시 수동 Sync), 이미지 태그 오타 시 `Synced + Degraded` 상태·기존 Pod 서비스 유지 여부·`kubectl set image`가 `selfHeal`로 되돌려지는 이유.

특정 주차의 시험 대비 요약본이나 실습 명령어 치트시트가 필요하시면 말씀해 주세요!

---

## [User] (step 37 | 2026-11-29T05:35:28Z)

github/com/jaewonlee02/devops이게 현재까지 내가 올린레포인데 확인하고 내가 못올린것들 알려줘

---

## [Assistant] (step 50 | 2026-11-29T05:36:56Z)

https://github.com/jaewonlee02/devops 레포지토리의 모든 브랜치, 커밋, PR, 이슈, 태그, Actions 이력, 그리고 주요 파일 내용까지 전부 확인했습니다.

결론부터 말씀드리면 **2~7주차는 꽤 잘 올라가 있는데**, **기본 브랜치가 `hi`로 꼬이면서 `hi`와 `main` 두 브랜치로 작업이 갈라졌고**, **9~14주차 보고서·GitHub Actions 워크플로·태그·프로젝트 제출물이 빠져 있습니다.**

---

## 1. 가장 먼저 알아야 할 치명적 문제: 브랜치 분리 (`hi` vs `main`)

- 현재 레포의 **기본 브랜치(Default branch)가 `main`이 아니라 `hi`**로 되어 있습니다. (2주차 `git switch -c hi` 상태에서 `gh repo create`를 실행해서 생긴 현상입니다.)
- 그 결과 작업물이 두 브랜치에 반쪽씩 흩어져 있습니다:
  - **`hi` 브랜치 (기본, 남들이 접속하면 보이는 화면)**: 루트 `README.md`, `week02`~`week07` 정리·캡처, 6~7주차 `guestbook/`만 있고 **9~14주차 내용은 전혀 없음**.
  - **`main` 브랜치**: 10~11주차 `guestbook/k8s/`와 12주차 `guestbook/tests/`가 올라와 있지만, 반대로 **루트 `README.md`와 `week02`~`week07` 정리본이 전부 빠져 있음**.
- 기본 브랜치가 `hi`라서 12~13주차에 만든 **PR #1, #4~#10이 전부 `base=hi`로 열려 있고 하나도 머지(Merge)되지 않은 상태**입니다.

---

## 2. 못 올린 것 & 반드시 수정해야 할 것 (우선순위순)

### ① 아예 빠져 있는 필수 파일 / 설정
1. **`.github/workflows/build.yml` 없음 (12주차 핵심)**
   - 어느 브랜치에도 워크플로 파일이 없고, **GitHub Actions 실행 기록(Runs)이 0건**입니다.
   - `c:\Users\Public\devops\week12.zip` 안의 `build.yml`을 루트 `.github/workflows/build.yml`로 올려 CI가 실제로 초록✓로 돌게 해야 합니다.
2. **9~12주차 과제 `README.md` 전부 누락**
   - `week09/README.md` (`kubectl get nodes`, 자가치유 `get pods -w`, 방명록 K8s 접속 캡처, "선언형" 설명)
   - `week10/README.md` (`replicas=5` 캡처, Service 로드밸런싱 hostname 기록, Pod 삭제 복구, `v1→v2` 롤링 업데이트·`rollout history`·롤백)
   - `week11/README.md` (`base64 -d` Secret 확인+이유, ConfigMap 변경 캡처, readiness `0/1`·liveness `RESTARTS` 증가 캡처, 트러블슈팅 3단 루틴)
   - `week12/README.md` (브랜치 보호 규칙 적용 후 PR→머지 방식으로 제출)
3. **14주차 개인 프로젝트 제출물 `project/README.md` 누락**
   - 14주차 발표(C반 11/30, A반 12/2, B반 12/3)용 `project/README.md` (아키텍처, 기술 스택, 실행·배포 절차, ConfigMap/Secret 설정, 커스터마이징 내역, **실패담 1~3개**)가 아직 없습니다.
4. **Git 태그(Tag) 6개 전부 누락 (현재 0개)**
   - 강의에서 요구한 태그가 하나도 푸시되지 않았습니다:
     - `week06`, `week07`, `week09`, `week10`, `week11`, `week12`
5. **`main` 브랜치 보호 규칙(Rulesets / Branch Protection) 미설정**
   - 현재 `main`, `hi` 모두 `protected: False`입니다. (4주차·12주차 과제: `main` 직접 push 차단 + PR 필수 + `build` 상태 검사 통과 필수)
6. **루트 `README.md` 목차 미갱신**
   - 현재 `hi` 브랜치의 `README.md`에 2~7주차만 있고, 9~13주차 및 `project/` 링크가 없습니다.

### ② 올려두었지만 깨져 있거나 위험한 파일 (꼭 고쳐야 함!)
1. **`main`의 `guestbook/app.py` 맨 마지막 줄에 문법 오류 잔존**
   - 12주차 문법 오류 테스트 커밋(`f5e3774`)에서 넣은 **`def broken(:`** 가 삭제되지 않고 그대로 남아 있습니다. 이 상태로는 앱 실행과 CI 린트가 무조건 실패합니다.
2. **`main`의 `guestbook/tests/test_app.py` 앞부분 누락**
   - `import unittest`, `import app as guestbook`, `class GuestbookTest(unittest.TestCase):`, `setUp()` 코드가 통째로 빠지고 `def test_health(self):`, `def test_add_and_read(self):`만 들어가 있어 `unittest`가 실행되지 않습니다. ([week12.zip](file:///c:/Users/Public/devops/week12.zip)의 `test_app.py`로 교체 필요)
3. **`main`에 `guestbook/k8s/secret.yaml`이 공개 커밋됨 (11주차 감점 주의 포인트)**
   - `REDIS_PASSWORD: "devops1234"`가 들어 있는 `secret.yaml`이 올라가 있고 `.gitignore`에도 빠져 있습니다.
   - 11주차 과제 기준: `git rm --cached guestbook/k8s/secret.yaml` + `.gitignore`에 `guestbook/k8s/secret.yaml` 추가 + 비밀번호를 `"CHANGE_ME"`로 바꾼 **`guestbook/k8s/secret.yaml.example`** 추가 필요.
4. **13주차 `argocd-application.yaml`이 `main`에 없고 미머지 PR에만 존재**
   - `ops/argocd-app` 브랜치(PR #5)에만 있고 `main`에는 없습니다. (참고: 파일 내부 `repoURL: https://github.com/jaewonlee02/devops.git`, `targetRevision: main`은 정확하게 잘 작성되어 있습니다.)
   - `guestbook/k8s/deployment.yaml`의 이미지도 아직 `:v1` 그대로라, CI 완주 후 생성된 짧은 커밋 SHA 태그로 바꾸는 13주차 최종 실습이 아직 반영되지 않았습니다.
5. **절대 머지하면 안 되는 브랜치 경고: `ops/revert-scale` (PR #7)**
   - 확인해 보니 `ops/revert-scale` 브랜치는 `main` 대비 **`guestbook/` 폴더 내 17개 파일 전체를 삭제하는 커밋**이 들어 있습니다! 실수로 머지하면 방명록 전체가 날아가므로 이 PR은 닫고 브랜치를 삭제하세요.

---

## 3. 주차별 업로드 현황 총정리표

| 주차 | 요구 과제 / 핵심 파일 | `hi` (현재 기본) | `main` | 상태 요약 |
| :--- | :--- | :---: | :---: | :--- |
| **2주차** | `README.md`(루트), `week02/README.md`, `hello.txt`, `text.txt` | ✅ 있음 | △ README 없음 | `hi`에 완료 *(중복 `.md` 1개 정리 권장)* |
| **3주차** | `week03/README.md`, `qwen-web/{chat.py, start.sh, start_with_export.sh, run_py.sh}` | ✅ 있음 | △ README 없음 | `hi`에 완료 *(중복 `.md`/루트 `chat.py` 정리 권장)* |
| **4주차** | `week04/README.md`, `backup.sh`, `site/index.html`, PR·Conflict·브랜치 보호 | △ 파일 있음 | △ README 없음 | `backup.sh` 로그 추가·PR 머지·브랜치 보호 미반영 (`test.html` 973KB 잔여) |
| **5주차** | `week05/README.md`, 캡처 4종, `docker-*.txt`, Issue #2→PR #3→Close | ✅ 완료 | ❌ 없음 | **가장 완벽하게 완료됨** (`hi` 기준) |
| **6주차** | `week06/README.md`, `Dockerfile`(주석 과제), `.bad`/`.custom`, **`week06` 태그** | △ 태그 누락 | ❌ 구버전 | `hi`에 내용·주석 잘 완료됨 (**태그 누락**) |
| **7주차** | `week07/README.md`, `compose.yaml`, `nginx.conf`, `.env.example`, **`week07` 태그** | △ 태그 누락 | △ README 없음 | `hi`에 내용 잘 완료됨 (**태그 누락**, `.env` 정상 제외) |
| **9주차** | `week09/README.md`, **`week09` 태그** | ❌ 없음 | ❌ 없음 | **전부 미업로드** |
| **10주차** | `guestbook/k8s/{deployment,service}.yaml`, `week10/README.md`, **`week10` 태그** | ❌ 없음 | △ YAML만 있음 | **README·태그 누락** |
| **11주차** | `configmap.yaml`, `redis.yaml`, `secret.yaml.example`(`secret.yaml` 제외), `week11/README.md`, **`week11` 태그** | ❌ 없음 | △ YAML만 있음 | **README·태그 누락**, **`secret.yaml` 노출 수정 필요** |
| **12주차** | `.github/workflows/build.yml`, `tests/test_app.py`, 브랜치 보호, `week12/README.md`, **`week12` 태그** | ❌ 없음 | ❌ 깨짐/누락 | **`build.yml` 없음, `app.py` 문법오류, `test_app.py` 깨짐, 보호/README/태그 누락** |
| **13주차** | `argocd-application.yaml`, GitOps 실습 PR 머지, CI 이미지 태그 반영 | ❌ 없음 | ❌ 미머지 | PR #5~#10 전부 미머지 상태 (`ops/revert-scale` 삭제 주의) |
| **14주차** | `project/README.md` (개인 프로젝트 완주 기록 및 발표 자료) | ❌ 없음 | ❌ 없음 | **미업로드** |

---

## 4. 깔끔하게 수습하는 추천 순서

1. **브랜치 정리**: `hi`의 `README.md`, `week02`~`week07`, 주석 달린 `Dockerfile` 등을 `main`으로 합친 뒤, GitHub `Settings → General → Default branch`를 **`main`**으로 변경하고 열려 있는 꼬인 PR(#1, #4~#10, 특히 `ops/revert-scale`) 정리.
2. **코드/보안 복구 (`main`)**:
   - `guestbook/app.py` 마지막 줄 `def broken(:` 제거
   - `guestbook/tests/test_app.py`를 [week12.zip](file:///c:/Users/Public/devops/week12.zip) 원본으로 복구
   - `guestbook/k8s/secret.yaml`을 `git rm --cached`로 빼고 `.gitignore` 등록 + `secret.yaml.example` 추가
3. **12~13주차 핵심 파일 추가**:
   - `.github/workflows/build.yml` 추가 후 푸시하여 **GitHub Actions 초록✓** 및 `ghcr.io/jaewonlee02/guestbook:<커밋해시>` 생성 확인
   - `argocd-application.yaml`을 루트에 추가하고 `guestbook/k8s/deployment.yaml` 이미지 태그를 CI 태그로 반영
   - GitHub `Settings → Rulesets`에서 `main` 브랜치 보호(PR 필수 + `build` 체크 필수) 설정
4. **누락된 보고서 & 태그 일괄 마무리**:
   - `week09`, `week10`, `week11`, `week12`, `project` 각각의 `README.md` 작성 및 루트 `README.md` 목차 갱신 (PR→머지)
   - `week06`, `week07`, `week09`, `week10`, `week11`, `week12` 태그 생성 후 `git push origin --tags`

원하시면 위 정리 작업을 로컬에서 바로 실행할 수 있는 **단계별 명령어 가이드**나, 누락된 **9~12주차 / `project/README.md` 템플릿**을 바로 작성해 드릴까요?

---

## [User] (step 51 | 2026-11-29T10:35:08Z)

일단 내 깃저장소 클론해오고 바로 올리지말고 로컬에서 정리좀 하고 한번에 올리자

---

## [Assistant] (step 72 | 2026-11-29T10:38:38Z)

로컬에 Git이 설치되어 있지 않아 `winget`으로 Git for Windows 설치를 시작했습니다. 설치가 완료되면 바로 저장소를 클론하고 로컬 정리를 진행하겠습니다.

---

## [Assistant] (step 77 | 2026-11-29T10:39:13Z)

`Git.Git` 설치 관리자가 관리자 권한을 요구하여, 대신 관리자 권한 없이 설치 가능한 `Git.MinGit`을 설치하고 있습니다. 완료되면 바로 저장소를 클론하겠습니다.

---

## [Assistant] (step 99 | 2026-11-29T10:41:02Z)

로컬 클론 및 1차 정리를 완료했습니다. **원격 저장소(`origin`)에는 아무것도 push하지 않았습니다.**

---

### 완료한 작업 내역

1. **로컬 Git 설치 및 클론**
   - `Git.MinGit` (`2.56.1.windows.1`)을 설치하고, [c:/Users/Public/devops/devops-repo](file:///c:/Users/Public/devops/devops-repo) 에 `https://github.com/jaewonlee02/devops.git` 을 클론했습니다.
   - 로컬 저장소 작성자(`user.name` / `user.email`)를 기존 커밋 기록(`Jae Won <ljw090302@gmail.com>`)과 동일하게 설정했습니다.

2. **`hi` 브랜치와 `main` 브랜치 로컬 통합 (`9bc82b9`)**
   - `origin/hi`의 `README.md`, `week02`~`week07` 전체, 주석이 달린 `guestbook/Dockerfile`, `Dockerfile.bad`, `Dockerfile.custom`, `templates/index.html`을 `main`으로 합쳤습니다.
   - `origin/main`의 최신 `compose.yaml`(`develop.watch` 포함), `agent.yaml`, `nginx.conf`, `guestbook/k8s/` 매니페스트들을 유지했습니다.

3. **깨진 파일 복구 · 보안 수정 · 누락 설정 추가 (`32eb857`)**
   - [app.py](file:///c:/Users/Public/devops/devops-repo/guestbook/app.py#L133-L135): 맨 끝에 남아 있던 문법 오류(`def broken(:`) 제거
   - [test_app.py](file:///c:/Users/Public/devops/devops-repo/guestbook/tests/test_app.py): [week12.zip](file:///c:/Users/Public/devops/week12.zip) 원본으로 복구 (`unittest` 전체 클래스 및 `setUp` 포함)
   - [build.yml](file:///c:/Users/Public/devops/devops-repo/.github/workflows/build.yml): [week12.zip](file:///c:/Users/Public/devops/week12.zip)의 GitHub Actions CI 워크플로 추가
   - [argocd-application.yaml](file:///c:/Users/Public/devops/devops-repo/argocd-application.yaml): `origin/ops/argocd-app` 브랜치에서 루트로 가져옴 (`repoURL: https://github.com/jaewonlee02/devops.git`, `targetRevision: main`)
   - **Secret 보안 정리**:
     - [secret.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/secret.yaml)은 로컬 파일만 남기고 Git 추적에서 제외(`git rm --cached`)
     - [.gitignore](file:///c:/Users/Public/devops/devops-repo/.gitignore) 중복 줄 정리 및 `guestbook/k8s/secret.yaml` 추가
     - [secret.yaml.example](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/secret.yaml.example) (`REDIS_PASSWORD: "CHANGE_ME"`) 생성

4. **검증 결과**
   - `git status -sb`: `## main...origin/main [ahead 10]` (작업 트리 깨끗함, 원격 미반영)
   - `git ls-files guestbook/k8s/secret.yaml`: 추적 목록에서 제거 확인
   - `git check-ignore -v guestbook/k8s/secret.yaml`: `.gitignore`에 의해 정상 무시 확인

---

### 아직 로컬에서 추가로 정리할 항목 (원격에 올리기 전)
- **9~12주차 `README.md` 작성**: `week09/README.md`, `week10/README.md`, `week11/README.md`, `week12/README.md`
- **14주차 개인 프로젝트**: `project/README.md` 작성
- **루트 [README.md](file:///c:/Users/Public/devops/devops-repo/README.md) 목차 갱신**: 9~13주차 및 `project/` 링크 추가
- **중복/불필요 파일 정리 여부 결정**: `week02/2주차(...).md`, `week03/3주차(...).md`, `week03/chat.py`, `week04/test.html`(973KB), `week04/install.sh` 등
- **Git 태그 생성**: `week06`, `week07`, `week09`, `week10`, `week11`, `week12`

어느 부분부터 로컬에서 이어서 정리할까요? (예: 누락된 `week09`~`week12` / `project/README.md` 초안 작성, 중복 파일 정리 등)

---

## [User] (step 100 | 2026-11-29T10:44:58Z)

프라이빗레포지토리 생성해서 일단 거기에 올려줘 
그리고 ppt 11이라고 적힌거 있을텐데 거기에보면 프로젝트관련된 설명있거든 확인하고 만들어주면 돼

---

## [Assistant] (step 112 | 2026-11-29T10:45:42Z)

PPT 11과 PPT 13의 프로젝트 요구사항 원문을 확인하고 있으며, 완료되는 대로 프로젝트 반영 내용과 프라이빗 레포 업로드 계획을 안내해 드리겠습니다.

---

## [Assistant] (step 141 | 2026-11-29T10:49:28Z)

PPT 11과 13의 요구사항에 맞춰 프로젝트 설정 변경과 `project/README.md` 작성을 완료하고 로컬 커밋(`project: 완주 기록`)까지 마쳤습니다. 현재 프라이빗 레포지토리 생성을 위해 GitHub CLI(`gh`)를 설치하고 있으며, 완료되면 인증 상태를 확인하겠습니다.

---

## [Assistant] (step 150 | 2026-11-29T10:50:04Z)

PPT 11 (`#51`~`#55`)과 PPT 13 (`#58`~`#62`) 요구사항에 맞춰 **프로젝트 설정 변경 + `project/README.md` + 루트 `README.md` 갱신**을 로컬 `main` 브랜치에 커밋(`e06edcd project: 완주 기록`)했고, GitHub CLI(`gh 2.106.0`) 설치까지 마쳤습니다.

다만 **현재 PC에 GitHub 로그인이 되어 있지 않아(`gh auth status`: 미로그인)** 프라이빗 레포지토리 생성 및 업로드는 로그인 직후 진행할 수 있습니다.

---

### 1. PPT 11 & 13 기준 프로젝트 구현·문서화 완료 내역

1. **설정 직접 변경 (`PPT 11 #53` 반영)**
   - [configmap.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/configmap.yaml):
     - `APP_TITLE`: `"방명록 (k8s)"` → `"이재원(202208175)의 DevOps 방명록"`
     - `THEME_COLOR`: `"#16a34a"` → `"#2563eb"`
   - [deployment.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/deployment.yaml):
     - `replicas`: `2` → `3`
   - [service.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/service.yaml):
     - `nodePort`: `30080` → `30090`
   - [index.html](file:///c:/Users/Public/devops/devops-repo/guestbook/templates/index.html#L33-L38):
     - `<span class="badge">Project CI/CD</span>` 배지 추가 (기존 `닉네임`, `방문 {{ visits * 100 }}회` 커스터마이징 유지)

2. **완주 기록 문서 작성 (`PPT 11 #52~#55`, `PPT 13 #59~#62`)**
   - [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md):
     - 설정 변경 비교표 및 Probe 고의 오류(`/devops`) → 원복(`/healthz`) 실험 명령어
     - 아키텍처 다이어그램 & CI/CD·GitOps 전체 흐름도
     - 기술 스택, 복붙 가능한 K8s(`minikube`) / Docker Compose 실행 방법, 배포 절차, ConfigMap/Secret/Resources 설명
     - **트러블슈팅 실패담 3개** (`hi`/`main` 브랜치 분리 및 `ops/revert-scale`, `app.py` `def broken(:` & `test_app.py` 누락, `secret.yaml` 노출 & Liveness Probe 경로 오류 실험)
     - 도구별 소감, 다시 시작할 때 먼저 할 일 3가지, **14주차 3분 발표 대본 요약**
   - [README.md](file:///c:/Users/Public/devops/devops-repo/README.md): `14주차 개인 프로젝트` 링크 및 주요 구성 파일 경로 추가

3. **로컬 Git 검증 결과**
   - `git status -sb`: `## main...origin/main [ahead 11]` (`origin`에 push하지 않음)
   - `git log --oneline -n 3`:
     - `e06edcd project: 완주 기록`
     - `32eb857 fix: 문법오류·테스트 복구, CI 워크플로·ArgoCD 설정 추가, secret.yaml 제외`
     - `9bc82b9 merge: hi 브랜치(2~7주차)와 main 브랜치 통합`
   - `git ls-files guestbook/k8s/secret.yaml`: 추적 제외 확인

---

### 2. 프라이빗 레포지토리에 올리기 위한 다음 단계 (GitHub 로그인 필요)

현재 이 PC에 GitHub 인증 정보가 없어 프라이빗 레포지토리 생성 권한이 막혀 있습니다. 새 PowerShell 창을 열어 아래 명령으로 브라우저 로그인만 해주세요:

```powershell
gh auth login
```
*(선택 항목: `GitHub.com` → `HTTPS` → `Yes` → `Login with a web browser`)*

로그인을 완료하신 뒤 **"로그인 완료했어, 올려줘"**라고 말씀해 주시면 제가 바로 프라이빗 레포지토리(예: `jaewonlee02/devops-private`)를 생성하고 로컬 `main` 브랜치를 푸시하겠습니다. 직접 올리시려면 로그인 후 아래 명령을 실행하시면 됩니다:

```powershell
cd c:\Users\Public\devops\devops-repo
gh repo create devops-private --private --source=. --remote=private --push
```

---

## [User] (step 151 | 2026-11-29T10:55:44Z)

로그인했어 올려줘

---

## [Assistant] (step 159 | 2026-11-29T10:56:32Z)

`jaewonlee02` 계정 로그인 확인 후 `devops-private` 프라이빗 레포지토리 생성 및 `main` 브랜치 푸시를 진행했습니다. 최종 확인이 끝나는 대로 결과를 보고드리겠습니다.

---

## [Assistant] (step 164 | 2026-11-29T10:56:52Z)

프라이빗 레포지토리 생성 및 푸시를 완료했습니다. 기존 공개 저장소(`origin`)에는 아무것도 올리지 않았습니다.

- **생성된 프라이빗 레포지토리**: https://github.com/jaewonlee02/devops-private
- **공개 설정 (`visibility`)**: `PRIVATE`
- **기본 브랜치 (`defaultBranchRef`)**: `main`
- **푸시된 최신 커밋**: `e06edcd` (`project: 완주 기록` — `hi`+`main` 통합, `app.py`/`test_app.py` 복구, `.github/workflows/build.yml` & `argocd-application.yaml` 추가, `secret.yaml` 제외 및 `secret.yaml.example` 추가, PPT 11·13 기준 프로젝트 커스터마이징 및 [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md) 포함)
- **로컬 원격 설정 (`git remote -v`)**:
  - `origin`: `https://github.com/jaewonlee02/devops.git` (미변경)
  - `private`: `https://github.com/jaewonlee02/devops-private.git` (`main` 추적 중)

---

## [User] (step 165 | 2026-11-29T10:58:31Z)

ppt내용 다  확인하고 만든거 맞지?

---

## [Assistant] (step 170 | 2026-11-29T10:59:13Z)

네, **[DevOps_11_쿠버네티스_설정과_상태_점검.pdf](file:///c:/Users/Public/devops/DevOps_11_쿠버네티스_설정과_상태_점검.pdf)(#51~#55)**와 **[DevOps_13_깃옵스.pdf](file:///c:/Users/Public/devops/DevOps_13_깃옵스.pdf)(#58~#62)** 원문을 전부 대조해서 만들었습니다.

다만 **코드·문서로 끝낼 수 있는 부분**과, **직접 클러스터/GitHub에서 확인해야 하는 부분**을 구분해서 정확히 알려드립니다.

---

### 1. PPT 11 & 13 요구사항 대비 완료 현황

| PPT 항목 | 요구 내용 | 반영 여부 | 확인 위치 |
| :--- | :--- | :---: | :--- |
| **PPT 11 `#52`** | 6주차 방명록 기반 개인 프로젝트, 파이프라인 완주 과정 기록 | ✅ 완료 | [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md) |
| **PPT 11 `#53`** | `APP_TITLE` 본인 이름/학번으로 변경 | ✅ 완료 | [configmap.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/configmap.yaml) (`이재원(202208175)의 DevOps 방명록`) |
| **PPT 11 `#53`** | `ConfigMap`으로 `THEME_COLOR` 변경 | ✅ 완료 | [configmap.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/configmap.yaml) (`#16a34a` → `#2563eb`) |
| **PPT 11 `#53`** | `replicas` 수정해보기 | ✅ 완료 | [deployment.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/deployment.yaml) (`2` → `3`) |
| **PPT 11 `#53`** | 포트 바꿔보기 | ✅ 완료 | [service.yaml](file:///c:/Users/Public/devops/devops-repo/guestbook/k8s/service.yaml) (`nodePort: 30080` → `30090`) |
| **PPT 11 `#53`** | Probe 경로 일부러 틀리게 한 뒤 원복해보기 | ⚠️ 문서만 작성 | 현재 PC에 Docker/minikube가 없어 명령어·절차·트러블슈팅만 기록됨 (아래 참고) |
| **PPT 11 `#53`** | 코드 수정 → 이미지 빌드·푸시 → 새 이미지 태그 확인 | ⚠️ 빌드 통과 / 푸시 권한 필요 | [index.html](file:///c:/Users/Public/devops/devops-repo/guestbook/templates/index.html) 수정 및 Actions 실행됨 (아래 결과 참고) |
| **PPT 11 `#54`** | 도구 사용 소감 + "다시 한다면 먼저 할 일" | ✅ 완료 | [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md) 8번 섹션 |
| **PPT 11 `#54`** | 실패담 1~3개 (`증상 → 확인 → 원인 → 조치 → 결과`) | ✅ 완료 | 본인 저장소 실제 오류 기반 3건 기록 (7번 섹션) |
| **PPT 11 `#54`** | `project/README.md` 경로 & 커밋 메시지 `project: 완주 기록` | ✅ 완료 | 커밋 `e06edcd` |
| **PPT 11 `#55`** | 14주차 3분 내외 발표 대비 | ✅ 완료 | 3분 발표 대본 요약 포함 (9번 섹션) |
| **PPT 13 `#59~#62`** | 6대 목차(아키텍처 ASCII·기술스택·복붙 실행법·배포 절차·설정·트러블슈팅) | ✅ 완료 | [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md) 1~7번 섹션 |

---

### 2. 방금 `devops-private`에서 실제로 돌아간 GitHub Actions 확인 결과

방금 푸시하면서 `Build and Push Image` 워크플로(`#46254757562`)가 자동 실행되어 로그를 확인해 보았습니다:
- **`ruff` 코드 검사 (Lint)**: ✅ 통과
- **`unittest` 앱 동작 테스트**: ✅ 통과
- **Docker 멀티 아키텍처(`linux/amd64`, `linux/arm64`) 빌드**: ✅ 통과
- **마지막 `ghcr.io/jaewonlee02/guestbook` 푸시 단계만 실패**:
  ```text
  denied: permission_denied: write_package
  ```
  - **원인**: PPT 12 (`#22`~`#23`)에 안내된 내용 그대로, 기존에 6주차 CLI로 만든 `ghcr.io/jaewonlee02/guestbook` 패키지에 `devops-private` 저장소의 **Actions 쓰기 권한**이 아직 연결되지 않아서입니다.
  - **해결**: `https://github.com/jaewonlee02?tab=packages` → `guestbook` → **Package settings** → **Manage Actions access** → **Add Repository**에서 `devops-private`*(나중에 본 레포로 올릴 땐 `devops`도)* 를 **Role: `Write`**로 추가한 뒤 Actions를 재실행하면 초록✓와 함께 새 커밋 태그(`e06edcd`) 이미지가 올라갑니다.

---

### 3. 완벽하게 마무리하려면 직접 하셔야 할 2가지 (솔직한 체크포인트)

1. **GHCR 권한 연결 → Actions 초록✓ 확인 → `deployment.yaml` 태그 반영**: 위 권한 추가 후 새 이미지 태그(`ghcr.io/jaewonlee02/guestbook:e06edcd` 등)가 생성되면 `deployment.yaml`의 `:v1`을 새 커밋 태그로 바꿔주면 PPT 11 `#53`의 마지막 항목까지 100% 실물 반영됩니다.
2. **실제 실습 환경(WSL/Docker/minikube)에서 1회 실행 및 캡처**: 현재 PC에는 WSL/Docker/minikube가 없어 클러스터에서 직접 띄운 스크린샷(`NodePort 30090` 접속 화면, 파란 테마 + 이름/학번 제목, `replicas 3`, Probe `/devops` 패치 시 `RESTARTS` 증가 화면)은 아직 문서에 이미지로 못 넣었습니다. 실습 PC에서 한 번 돌려보고 캡처를 `project/`에 추가하시면 발표 자료로도 훨씬 강력해집니다.
3. *(PPT 11 `#55` 교수님 주의사항)* 발표 전에 [project/README.md](file:///c:/Users/Public/devops/devops-repo/project/README.md)의 명령어·다이어그램·3분 대본을 한 번 꼭 읽어보시고 본인 말로 설명할 수 있게 숙지해 두시면 좋습니다.

원하시면 GHCR 권한 추가하신 뒤 워크플로 재실행 + `deployment.yaml` 태그 갱신까지 바로 확인해 드릴까요? 아니면 누락된 `week09`~`week12` README나 발표용 PPT 초안을 이어서 만들어 드릴까요?

---

## [User] (step 171 | 2026-11-29T11:01:40Z)

누락된거 만들어줘 양식은 내가 전에 만들었던느낌대로 해주고 
추가로 현재 프로젝트 폴더에있는건 다확인하고 만드는거지 순서대로?

---

## [Assistant] (step 214 | 2026-11-29T11:05:48Z)

현재 프로젝트 폴더([devops-repo](file:///c:/Users/Public/devops/devops-repo)) 내 모든 파일과 기존 `week05`~`week07` README 양식(평서체, 이모지 없음, `오늘 배운 핵심 내용` → `지난주와 달라진 점` → 주제별 정리/표/명령어 → `혼자 해보기` 표)에 맞춰 **9~13주차 `README.md`를 순서대로 작성**하고, 루트 목차와 누락된 Git 태그까지 모두 `private` 저장소(`https://github.com/jaewonlee02/devops-private`)에 푸시했습니다. (`origin`에는 올리지 않았습니다.)

---

### 1. 순서대로 생성·커밋·푸시한 내역

| 순서 | 커밋 | 파일 / 내용 | 부여한 태그 |
| :---: | :--- | :--- | :---: |
| 1 | `d36d238` | [week09/README.md](file:///c:/Users/Public/devops/devops-repo/week09/README.md) — `kubectl`/`minikube`, 선언형 조정 루프, 클러스터 구조, Deployment 자가 치유 | `week09` |
| 2 | `5fc7624` | [week10/README.md](file:///c:/Users/Public/devops/devops-repo/week10/README.md) — YAML 4대 필드, Label/Selector, `Service`(NodePort), 롤링 업데이트/롤백, 10번 자료(`왜 굳이`) 정리 | `week10` |
| 3 | `d9ad084` | [week11/README.md](file:///c:/Users/Public/devops/devops-repo/week11/README.md) — ConfigMap/Secret(`base64` 한계 및 `secret.yaml` 제외 내역), Redis 연동, `resources`, Probe, 트러블슈팅 3단 루틴 | `week11` |
| 4 | `2265001` | [week12/README.md](file:///c:/Users/Public/devops/devops-repo/week12/README.md) — CI/CD, GitHub Actions(`build.yml`, `test_app.py`), `ruff` vs `compileall`, 브랜치 보호, 실제 Actions `#46254757562` 결과 기록 | `week12` |
| 5 | `e412369` | [week13/README.md](file:///c:/Users/Public/devops/devops-repo/week13/README.md) — GitOps(Argo CD), 배포 전략 4종+A/B, Prometheus/Grafana 모니터링<br>[README.md](file:///c:/Users/Public/devops/devops-repo/README.md) — 2~14주차 전체 목차 순서대로 갱신 | `week06`, `week07` (`2849243`에 부여) |

---

### 2. 검증 결과
- `git status -sb`: `## main...private/main` (작업 트리 깨끗함)
- `git ls-remote --tags private`: `week06`, `week07`, `week09`, `week10`, `week11`, `week12` 총 6개 태그 전부 푸시 확인
- **주의사항 (사실 기반 기록)**: 기존 `week06`·`week07` 스타일에 맞춰 존재하지 않는 가짜 캡처나 임의의 출력값을 만들지 않았으며, `minikube`에서 직접 실행한 화면 캡처가 필요한 칸(`week09`~`week11` `혼자 해보기` 일부)은 "실습 PC에서 실행 후 캡처 추가 예정"으로 정직하게 남겨두었습니다.

---

## [User] (step 215 | 2026-11-29T11:14:54Z)

현재 이프로젝트에서 나눈대화들을 다른pc에 가져가고싶어 
작업물들이랑

---

