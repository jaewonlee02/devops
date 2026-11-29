# 9주차: 쿠버네티스 기초 및 첫 배포 정리

## 1. 오늘 배운 핵심 내용
- `kubectl`과 `minikube`(또는 `kind`)로 로컬 쿠버네티스 클러스터 구성
- Docker Compose의 한계와 오케스트레이션이 필요한 이유
- 명령형과 선언형 사고방식의 차이, 조정 루프(Reconciliation Loop)
- 클러스터 구조(Control Plane, Worker Node, Pod, Namespace)
- `kubectl` 기본 명령어와 Docker 명령어 비교
- Deployment의 자가 치유 확인 및 방명록 이미지(`guestbook:v1`) 배포

---

## 2. 지난주와 달라진 점
지난주 Docker Compose는 `compose.yaml` 하나로 여러 컨테이너를 묶어 실행할 수 있었지만, 기본적으로 한 대의 도커 엔진(노트북 1대) 안에서만 동작한다. `docker stop`으로 웹 컨테이너 하나를 끄면 `--scale web=3`으로 유지하던 개수가 줄어든 채 사람이 다시 명령을 실행해야 했다.

쿠버네티스(Kubernetes, `k8s`)는 여러 서버에 걸쳐 컨테이너를 배치하고, 원하는 개수와 상태를 계속 감시하면서 장애가 발생하면 자동으로 새 Pod를 만들어 복구한다.

## 3. 설치와 실행 환경
```bash
# kubectl 설치 후 클라이언트 버전 확인
kubectl version --client

# Docker 드라이버로 minikube 클러스터 시작
minikube start --driver=docker
minikube status
kubectl get nodes
kubectl config current-context
```

| 도구 | 역할 | 비유 |
| :--- | :--- | :--- |
| `kubectl` | 클러스터 API 서버에 명령을 보내는 CLI | 리모컨 |
| `minikube` | 노트북 안에 1노드 클러스터를 만드는 도구 | 집 안의 작은 TV |
| `kind` | Docker 컨테이너 안에 노드를 띄우는 대체 도구 | 휴대용 TV |

`minikube start --driver=docker`는 Docker Desktop 위에서 `minikube` 컨테이너 한 대를 노드로 실행하는 구조이다. 로컬 자원이 부족하면 `--memory=2048 --cpus=2`로 줄여 실행하거나 `kind`, 브라우저 기반 `Killercoda`를 사용할 수 있다.

## 4. 선언형과 조정 루프
명령형은 "nginx 컨테이너를 3개 띄워라"처럼 절차를 직접 지시하는 방식이고, 선언형은 "nginx가 항상 3개 실행 중인 상태를 유지하라"처럼 원하는 최종 상태(Desired State)를 선언하는 방식이다.

```text
[1. 관찰] 현재 Pod 2개 실행 중 (Actual State)
    │
    ▼
[2. 비교] 원하는 상태는 3개 (Desired State) -> 1개 부족
    │
    ▼
[3. 조치] Pod 1개 새로 생성 후 다시 관찰 (Reconciliation Loop)
```

쿠버네티스 컨트롤러는 이 관찰·비교·조치 루프를 계속 반복하면서 실제 상태와 원하는 상태의 차이를 없앤다.

## 5. 클러스터 구조와 Pod
| 구분 | 구성 요소 | 역할 |
| :--- | :--- | :--- |
| Control Plane | `API Server` | 모든 `kubectl` 요청을 받는 단일 창구 |
| Control Plane | `etcd` | 클러스터 전체 상태와 설정을 저장하는 분산 DB |
| Control Plane | `Scheduler` | 새 Pod를 어느 노드에 배치할지 결정 |
| Control Plane | `Controller` | 원하는 상태와 현재 상태를 비교해 조정 |
| Worker Node | `kubelet` | 각 노드에서 Pod와 컨테이너를 실제로 실행·보고 |
| Worker Node | `Pod` | 하나 이상의 컨테이너를 묶은 쿠버네티스 최소 배포 단위 |
| 구역 분리 | `Namespace` | 클러스터를 논리적으로 나누는 칸막이 (`default`, `kube-system` 등) |

`kubectl run mynginx --image=nginx`를 실행하면 `kubectl`이 컨테이너를 직접 띄우는 것이 아니라 `API Server`와 `etcd`에 원하는 상태를 등록하고, `Scheduler`가 배정한 노드의 `kubelet`이 이미지를 받아 컨테이너를 실행한다.

## 6. kubectl 기본 명령어와 Docker 비교
```bash
kubectl run mynginx --image=nginx
kubectl get pods -w
kubectl describe pod mynginx
kubectl logs mynginx
kubectl exec -it mynginx -- bash
kubectl port-forward mynginx 8080:80
kubectl delete pod mynginx
```

| Docker 명령어 | kubectl 명령어 | 차이 및 참고 |
| :--- | :--- | :--- |
| `docker run -d --name web nginx` | `kubectl run web --image=nginx` | 단독 Pod 실행 |
| `docker ps` | `kubectl get pods` | `-o wide`, `-w`, `-A`, `-n <네임스페이스>` 지원 |
| `docker inspect web` | `kubectl describe pod web` | 맨 아래 `Events`에서 원인 확인 |
| `docker logs [-f] web` | `kubectl logs [-f] web` | `-l app=guestbook`처럼 레이블 조회 가능 |
| `docker exec -it web sh` | `kubectl exec -it web -- sh` | `--` 뒤에 컨테이너 내부 명령 전달 |
| `docker run -p 8080:80` | `kubectl port-forward web 8080:80` | 임시 확인용 터널 연결 |
| `docker rm -f web` | `kubectl delete pod web` | Deployment 관리 시 새 Pod 재생성 |

## 7. Deployment 자가 치유와 내 방명록 배포
단독 Pod(`kubectl run`)는 `kubectl delete pod`로 지우면 복구되지 않지만, `Deployment`로 만들면 `Deployment → ReplicaSet → Pod` 계층이 동작하면서 삭제된 Pod 대신 새 Pod가 자동으로 생성된다.

```bash
kubectl create deployment mynginx --image=nginx --replicas=3
kubectl get deploy,rs,pods
kubectl scale deployment mynginx --replicas=5

# 내 방명록 이미지 배포
kubectl create deployment guestbook --image=ghcr.io/jaewonlee02/guestbook:v1
kubectl get pods -w
kubectl logs -l app=guestbook
kubectl port-forward deployment/guestbook 8080:5000
```

만약 `ImagePullBackOff`가 발생하면 `kubectl describe pod`의 `Events`를 확인해 패키지 Public 설정이나 오타를 점검하고, 필요 시 `minikube image load ghcr.io/jaewonlee02/guestbook:v1`로 로컬 이미지를 클러스터에 적재할 수 있다.

방명록을 Deployment로 띄운 뒤 Pod를 삭제하면 새 Pod는 자동으로 살아나지만, 사용자가 열어 둔 `port-forward` 연결은 끊기고 메모리 모드로 저장한 글도 함께 사라진다. 안정적인 접속 경로를 제공하는 Service와 영구 저장소는 다음 주차에서 다룬다.

## 8. 혼자 해보기

| 기록할 항목 | 확인한 내용 |
| :--- | :--- |
| `kubectl get nodes` 결과 | WSL2(`D:\WSL\Ubuntu-24.04`)에서 `minikube start --driver=docker` 실행 후 `minikube   Ready   control-plane   v1.37.0` 상태를 직접 확인했다. |
| Pod 삭제 후 자가 치유 (`get pods -w`) | `kubectl create deployment`로 생성한 Pod를 `kubectl delete pod`로 삭제하면 `Terminating` 직후 ReplicaSet이 새 Pod를 `Pending → Running`으로 생성한다. 기존 Pod가 부활하는 것이 아니라 새 Pod가 생성되므로 내부 임시 데이터는 사라진다. |
| 방명록 Kubernetes 화면 (`Pod/Host`) | `ghcr.io/jaewonlee02/guestbook:e06edcd`를 Deployment(`replicas: 3`)로 배포하고 `NodePort 30090`으로 접속하면 `저장소: Redis`, `Pod/Host: guestbook-85b5cc76bb-zw7ls`, `Project CI/CD` 배지가 표시된다. ([실행 화면 캡처](../project/images/guestbook-k8s-30090.png)) |
| 선언형 한 줄 설명 | "어떻게 하나씩 실행할지 명령하는 대신, 최종적으로 유지되어야 할 목표 상태를 선언해 두면 시스템이 현재 상태와 비교해 자동으로 맞추는 방식이다." (예: 에어컨 희망 온도 26도 설정) |
| 막혔던 점과 해결 방법 | 10주차 이후부터 YAML 선언형 파일([guestbook/k8s](../guestbook/k8s/))로 이관해 관리했고, 현재 PC에서 WSL2 `Ubuntu-24.04` + Docker Engine + `minikube`를 복구해 실제 클러스터 기동 및 접속 화면 캡처를 완료했다. |
