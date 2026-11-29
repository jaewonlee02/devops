# 10주차: 쿠버네티스 배포와 서비스, 도구 선택 기준 정리

## 1. 오늘 배운 핵심 내용
- YAML 매니페스트 작성과 선언형 배포(`kubectl apply -f`)
- Deployment, ReplicaSet, Pod 3층 계층 구조와 붕어빵 틀(`template`) 개념
- Label과 Selector를 이용한 오브젝트 연결 규칙
- Service(`ClusterIP`, `NodePort`, `LoadBalancer`)와 포트 3종 흐름
- 스케일링, 무중단 롤링 업데이트, `rollout undo` 롤백과 이력 기록
- WSL, Git, Docker, Compose, Kubernetes를 "왜 굳이" 쓰는지 판단하는 기준

---

## 2. 지난주와 달라진 점
9주차에서는 `kubectl create deployment` 같은 명령형으로 띄우고 `port-forward`로 접속했다. 명령형은 무엇을 바꿨는지 파일과 Git 기록이 남지 않아 다른 팀원이나 다른 클러스터에서 재현하기 어렵고, `port-forward`는 Pod가 삭제되면 연결이 끊긴다.

10주차부터는 [guestbook/k8s](../guestbook/k8s/) 아래에 `deployment.yaml`과 `service.yaml`을 작성해 Git으로 관리하고, 고정된 대표 주소와 로드밸런싱을 제공하는 `Service`를 연결한다.

## 3. 핵심 오브젝트와 YAML 4대 필드
쿠버네티스 리소스는 `Deployment`(버전과 업데이트 전략 관리) → `ReplicaSet`(원하는 Pod 개수 유지) → `Pod`(실제 컨테이너 실행)의 3층 구조로 동작한다. 사용자는 `Deployment`만 작성하고 `ReplicaSet`과 `Pod`는 쿠버네티스가 자동으로 관리한다.

| 필수 필드 | 의미 | 예시 (`Deployment` / `Service`) |
| :--- | :--- | :--- |
| `apiVersion` | 리소스의 API 버전 | `apps/v1` (`Deployment`) / `v1` (`Service`) |
| `kind` | 오브젝트 종류 | `Deployment` / `Service` |
| `metadata` | 이름표(`name`, `labels`) | `name: guestbook` |
| `spec` | 원하는 상태 명세 | `replicas`, `selector`, `template` / `type`, `ports` |

Deployment의 `spec.template`은 Pod를 찍어내는 붕어빵 틀과 같다. 틀을 바꾸어 `kubectl apply -f`를 실행하면 변경이 없을 때는 `unchanged`, 수정된 부분만 반영할 때는 `configured`가 출력되는 **멱등성(Idempotency)**을 가진다.

## 4. 레이블, 셀렉터와 서비스
Deployment와 Service가 Pod를 정확히 찾으려면 아래 세 곳의 레이블이 일치해야 한다.

```text
1. deployment.yaml -> spec.selector.matchLabels   (app: guestbook)
2. deployment.yaml -> spec.template.metadata.labels (app: guestbook)
3. service.yaml    -> spec.selector               (app: guestbook)
```

Deployment 내부의 두 곳이 다르면 `apply` 자체가 실패하고, Service의 `selector`만 다르면 에러는 나지 않지만 `kubectl describe svc guestbook`의 `Endpoints`가 비어 접속이 되지 않는다.

```text
브라우저 (노드IP:30080 / 프로젝트 30090)
   │
   ▼
[NodePort: 30080 (30000~32767)] -> [Service port: 80] -> [Pod targetPort: 5000]
```

| Service 타입 | 설명 | 사용 목적 |
| :--- | :--- | :--- |
| `ClusterIP` | 클러스터 내부 전용 IP (기본값) | DB 같은 내부 통신 (`redis`) |
| `NodePort` | 모든 노드의 특정 포트로 외부 노출 | 로컬/실습 외부 접속 (`guestbook`) |
| `LoadBalancer` | 클라우드 로드밸런서 연동 | 실제 운영 외부 서비스 |

Service를 만들면 `coredns`에 `guestbook`(같은 네임스페이스) 또는 `guestbook.default.svc.cluster.local`(전체 FQDN) 이름으로 자동 등록된다. 관련 매니페스트는 [deployment.yaml](../guestbook/k8s/deployment.yaml)과 [service.yaml](../guestbook/k8s/service.yaml)에 작성했다. *(이후 11·14주차 설정 반영으로 현재 저장소의 `deployment.yaml`에는 `replicas: 3`, `envFrom`, `resources`, `probe`가 추가되었고 `service.yaml`의 `nodePort`는 `30090`으로 변경되어 있다.)*

## 5. 스케일링, 롤링 업데이트와 롤백
```bash
# 문법·규칙 사전 검사 후 적용
kubectl apply -f guestbook/k8s/deployment.yaml --dry-run=server
kubectl apply -f guestbook/k8s/deployment.yaml
kubectl apply -f guestbook/k8s/service.yaml

# 스케일링 및 Service 로드밸런싱 확인
kubectl scale deployment guestbook --replicas=4
kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8 9 10; do wget -q -T 3 -O- http://guestbook/healthz; echo; done'

# 롤링 업데이트 및 롤백
kubectl set image deployment/guestbook web=ghcr.io/jaewonlee02/guestbook:v2
kubectl rollout status deployment/guestbook
kubectl rollout history deployment/guestbook
kubectl annotate deployment/guestbook kubernetes.io/change-cause="v2: 제목 변경"
kubectl rollout undo deployment/guestbook
```

- **롤링 업데이트**: `template`이 바뀌면 새 `ReplicaSet`이 생성되어 새 Pod를 띄워 `Ready`를 확인한 뒤 옛 Pod를 하나씩 내리므로 서비스 중단 없이 교체된다.
- **롤백**: `rollout undo`는 코드를 다시 빌드하지 않고 개수 `0`으로 남아 있던 이전 `ReplicaSet`을 다시 늘려 복구한다. 리비전 번호는 되돌려도 새 번호로 증가한다(`1 → 2 → 3`).
- **`git revert` vs `git reset`**: `git revert`는 과거 커밋을 지우지 않고 변경을 되돌리는 새 커밋을 추가해 `rollout undo`와 비슷하고, `git reset`은 브랜치 기준점을 과거로 옮긴다.
- **실무 주의**: `kubectl scale`이나 `kubectl set image`만 실행하면 YAML 파일에는 예전 값이 남아 다음 `apply -f` 때 되돌아가므로, 파일 수정 후 `apply`하고 Git에 남기는 방식을 사용한다.

## 6. 왜 굳이 이 도구들을 쓰는가 (10번 강의자료 정리)
| 질문 | 해결하려는 문제 | 언제 쓰지 않아도 되는가 |
| :--- | :--- | :--- |
| `WSL / Ubuntu` | 윈도우에서 리눅스 서버와 동일한 CLI 개발 환경 준비 | 윈도우 네이티브 도구만으로 충분한 단일 작업 |
| `Git / GitHub` | 코드 변경 이력 추적 및 PR 기반 안전한 협업 | 임시 1회성 테스트 파일 |
| `Docker` | 실행 환경을 이미지로 묶어 다른 PC/서버에서 재현 | 내 PC 한 곳에서만 바로 실행하는 간단한 스크립트 |
| `Docker Compose` | 앱·DB·프록시 여러 컨테이너를 한 파일로 함께 실행 | 단일 컨테이너만 필요할 때 |
| `Kubernetes` | 여러 복제본 유지, 장애 시 재생성, 롤링 업데이트 | 작은 서비스나 서버 1대 운영 |

"무엇을 쓸까"보다 먼저 "어떤 문제가 있는가"를 따져야 하며, AI 에이전트가 CLI 명령어를 대신 실행해 주는 시대일수록 사람이 명령어의 의미와 결과를 읽고 검토·판단할 수 있어야 한다.

## 7. 혼자 해보기

| 기록할 항목 | 확인한 내용 |
| :--- | :--- |
| `deployment.yaml`과 `service.yaml` 작성 | [deployment.yaml](../guestbook/k8s/deployment.yaml)과 [service.yaml](../guestbook/k8s/service.yaml)에 작성해 Git으로 관리하고 있다. |
| `replicas=5` 확장 및 `kubectl get pods` | `kubectl scale deployment guestbook --replicas=5` 실행 시 `guestbook-<hash>-...` Pod 5개가 생성된다. *(실습 PC의 minikube에서 실행 캡처 보완 예정)* |
| Service 로드밸런싱 hostname 확인 | `busybox`로 `http://guestbook/healthz`를 연속 조회하거나 `minikube service guestbook` 새로고침 시 서로 다른 Pod hostname으로 요청이 분산된다. |
| Pod 강제 삭제 후 자동 복구 | `kubectl delete pod <pod명>` 실행 시 ReplicaSet이 설정된 `replicas` 수를 맞추기 위해 즉시 새 Pod를 생성한다. |
| `v1 → v2` 롤링 업데이트와 `rollout history` / 롤백 | `kubectl set image`로 새 ReplicaSet 전환을 확인하고, `kubectl rollout history deployment/guestbook` 확인 후 `kubectl rollout undo deployment/guestbook`으로 이전 리비전 복구 절차를 정리했다. |
| 메모리 모드 한계 체감 | Redis를 붙이기 전 메모리 모드에서는 Service가 Pod 2개로 요청을 분산할 때 각 Pod의 메모리가 달라 작성한 글이 보였다 안 보였다 하는 문제가 발생하며, 이는 11주차 Redis 연동으로 해결했다. |
