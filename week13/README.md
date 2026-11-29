# 13주차: GitOps(Argo CD), 배포 전략, 모니터링 정리

## 1. 오늘 배운 핵심 내용
- GitOps 개념("Git이 곧 진실", Single Source of Truth)과 Push vs Pull 배포 방식 비교
- Argo CD 설치·등록과 `Sync`, `Drift`, `Prune`, `Self-heal` 동작 확인
- `git revert` 롤백이 `kubectl rollout undo`와 다른 이유
- 배포 전략 4가지(`Recreate`, `RollingUpdate`, `Blue/Green`, `Canary`)와 `A/B 테스트` 차이
- 관측 가능성(메트릭, 로그, 트레이스), 골든 시그널 4가지, Prometheus와 Grafana 모니터링

---

## 2. 지난주와 달라진 점
12주차에서 GitHub Actions로 코드 검사·테스트·`ghcr.io` 이미지 푸시까지 자동화했지만, 새 이미지를 클러스터에 반영하는 단계는 여전히 사람이 `kubectl set image`로 직접 실행해야 했다.

13주차에서는 루트에 [argocd-application.yaml](../argocd-application.yaml)을 배치해 Git 저장소(`guestbook/k8s`)와 쿠버네티스 클러스터를 자동으로 동기화하는 GitOps 구조를 완성하고, 배포 이후 상태를 숫자와 그래프로 감시하는 모니터링 체계를 확인했다.

## 3. GitOps와 Argo CD
| 구분 | Push 방식 (외부 CI 직접 배포) | Pull 방식 (GitOps / Argo CD) |
| :--- | :--- | :--- |
| 동작 주체 | 외부 CI 서버가 클러스터에 `kubectl apply` | 클러스터 내부 Argo CD가 Git을 감시해 당겨옴 |
| 보안·방화벽 | CI에 클러스터 권한/접속 경로 부여 필요 | 외부에 클러스터 권한 불필요, 내부→외부 통신 |
| 변경·복구 | 배포 기록과 Drift 감지를 별도로 구축 | Git 이력이 곧 배포 기록, `selfHeal`로 자동 원복 |

```text
Git (Desired State)  <── 2~3분 감시/비교 ──  Argo CD  ──동기화──▶  Kubernetes (Actual State)
  guestbook/k8s/                           (argocd)                Deployment / Service / Pod
```

[argocd-application.yaml](../argocd-application.yaml)은 `guestbook/k8s/` 바깥인 저장소 루트에 둔다. 안에 넣으면 Argo CD가 자기 자신(`Application`)의 설정까지 관리 대상에 포함하게 된다.

- **`prune: true`**: Git에서 매니페스트 파일을 삭제(`git rm`)하면 클러스터에서도 해당 리소스를 자동으로 제거한다.
- **`selfHeal: true`**: 누군가 `kubectl scale` 등으로 클러스터 상태를 직접 바꾸는 Drift(`OutOfSync`)가 발생하면 수 초 내에 Git 기준으로 되돌린다.
- **`Synced + Degraded` 상태**: Git에 적힌 내용대로 클러스터에 동기화는 완료(`Synced`)되었지만, Git에 적힌 이미지 태그 오타 등으로 Pod가 `ImagePullBackOff` 상태가 되어 서비스가 비정상(`Degraded`)일 때 나타난다.
- **GitOps에서의 롤백**: `selfHeal`이 켜져 있으면 `kubectl rollout undo`로 되돌려도 Argo CD가 다시 Git 상태로 덮어쓰므로, 반드시 `git revert` PR을 머지해 Git의 선언 자체를 되돌려야 한다.

```bash
# Argo CD 설치 및 접속 (네임스페이스 argocd 주의)
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8443:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# Application 등록
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd
```

| 실습 시나리오 | 확인하는 원리 |
| :--- | :--- |
| `deployment.yaml`의 `replicas` 변경 PR 머지 | `kubectl` 없이도 Argo CD가 감지해 Pod 수 자동 조정 |
| 수동 `kubectl scale --replicas=10` 실행 | Drift 발생 후 `selfHeal: true`로 Git 값으로 자동 원복 |
| `git revert` PR 머지 | Git 이력 기반 안전한 롤백 수행 |
| `hello.yaml` 추가 후 `git rm` PR 머지 | `prune: true`로 클러스터 리소스 자동 생성 및 삭제 |
| `index.html` 수정 → CI 빌드 → `deployment.yaml` 태그 PR | 코드 수정부터 클러스터 롤링 업데이트까지 전체 완주 |

## 4. 배포 전략과 A/B 테스트
| 전략 | 교체 방식 | 특징 및 장단점 | 적합한 상황 |
| :--- | :--- | :--- | :--- |
| `Recreate` | 기존 Pod 전부 내린 뒤 새 Pod 생성 | 서비스 중단 발생, 두 버전 공존 없음 | DB 스키마 비호환 등 동시 실행 불가 시 |
| `RollingUpdate` | 새 Pod를 늘리며 기존 Pod 순차 축소 | 기본 전략, 무중단 전환, 잠깐 두 버전 공존 | 평상시 일반적인 배포 |
| `Blue/Green` | 새 버전을 모두 띄운 뒤 `Service selector` 전환 | 즉시 통째 롤백 가능, 자원 2배 필요 | 순간 전환·즉각 복구가 중요할 때 |
| `Canary` | 전체 중 일부 비율(`replicas` 비율 등)만 신버전 노출 | 에러율·응답시간 확인 후 점진 확대 | 큰 변경을 안전하게 검증할 때 |

**`Canary` vs `A/B 테스트`**: `Canary`는 "새 버전이 장애 없이 안전한가?"(에러율·응답시간 등 운영 지표)를 몇 분~몇 시간 검증하는 배포 전략이고, `A/B 테스트`는 "어느 화면/문구가 더 효과적인가?"(클릭률·전환율 등 비즈니스 지표)를 며칠~몇 주 비교하는 실험이다.

## 5. 모니터링 (Observability)
"측정할 수 없으면 개선할 수 없다"는 원칙 아래 시스템 상태를 파악하는 3대 수단과 구글 운영팀의 골든 시그널 4가지를 다뤘다.

| 구분 | 수집 대상 | 대표 도구 | 묻는 질문 |
| :--- | :--- | :--- | :--- |
| 메트릭 (Metrics) | 시간에 따른 숫자 지표 (CPU, 메모리, 요청 수) | Prometheus, Grafana | 무엇이 이상한가? |
| 로그 (Logs) | 이벤트와 오류의 텍스트 기록 | Loki, ELK, `kubectl logs` | 왜 이상한가? |
| 트레이스 (Traces) | 분산 서비스 간 요청 경로와 구간별 소요 시간 | Jaeger, OpenTelemetry | 어디서 느려졌는가? |

- **골든 시그널 4가지**: 지연(Latency), 트래픽(Traffic), 에러(Errors), 포화(Saturation).
- **Prometheus & Grafana 구조**: Prometheus가 대상의 `/metrics` 엔드포인트에서 지표를 주기적으로 **Pull** 방식으로 수집해 저장하고, Grafana가 대시보드로 시각화하며, Alertmanager가 임계치 지속 초과 시 알림을 보낸다.

```bash
# kubectl top 사용을 위한 metrics-server 활성화
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods

# Helm으로 Prometheus + Grafana 스택 설치
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80

# 부하 테스트 후 반드시 load Pod 삭제 (미삭제 시 백그라운드 무한 요청)
kubectl run load --image=busybox --restart=Never -- sh -c "while true; do wget -q -O /dev/null http://guestbook/; done"
kubectl delete pod load
```

로그 확인 시 `kubectl logs -l app=guestbook --tail=20`처럼 `-l` 옵션은 기본적으로 Pod당 최근 10줄만 출력하므로 `--tail`을 지정하고, 알림(Alert)은 순간 스파이크가 아니라 사람이 직접 조치해야 할 지속 상태(예: 메모리 limit 90% 5분 유지)에만 울리도록 설계한다.

## 6. 전체 파이프라인과 프로젝트 연결
```text
코드 수정 ──▶ git push ──▶ PR (Branch Protection) ──▶ CI (ruff, unittest, buildx) ──▶ ghcr.io:<short-sha>
    ▲                                                                                         │
    │                                                                                         ▼
Grafana 모니터링 ◀── Kubernetes (자가 치유, 롤링 업데이트) ◀── Argo CD Sync ◀── deployment.yaml 태그 PR
```

1주차부터 13주차까지 학습한 전체 파이프라인을 방명록 프로젝트에 적용하고 설정을 커스터마이징해 완주한 최종 정리 및 3분 발표 대본은 [project/README.md](../project/README.md)에 기록했다.
