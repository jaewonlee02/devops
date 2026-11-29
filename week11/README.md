# 11주차: 쿠버네티스 설정 분리, Redis 연결, 상태 점검 정리

## 1. 오늘 배운 핵심 내용
- 설정을 이미지와 코드에서 분리해야 하는 이유 (12-Factor App, 무상태)
- `ConfigMap`과 `Secret`의 구조, `base64` 인코딩의 한계
- `redis.yaml` 배포를 통한 방명록 데이터 공유와 `resources` 자원 제한
- `livenessProbe`(`/healthz`)와 `readinessProbe`(`/readyz`) 동작 및 실패 실험
- 트러블슈팅 3단 루틴 (`get pods → describe pod → logs`)

---

## 2. 지난주와 달라진 점
10주차까지는 Pod가 메모리 모드로 동작해 Pod가 여러 개이거나 재시작되면 방명록 글이 서로 다르게 보이거나 사라졌다. 또한 비밀번호 같은 민감한 설정을 YAML에 직접 적어 공개 GitHub에 올리면 보안 사고로 이어질 수 있고, 프로세스는 떠 있지만 응답을 못 하는 상태도 감지하지 못했다.

11주차에서는 `ConfigMap`과 `Secret`으로 설정을 분리하고, `ClusterIP` 서비스로 Redis를 연결해 앱 Pod를 무상태(Stateless)로 만들며, `Probe`로 상태 점검을 추가했다.

## 3. ConfigMap과 Secret
*Build once, run anywhere* 원칙에 따라 같은 컨테이너 이미지를 그대로 두고 개발/테스트/운영 환경별 설정만 바깥에서 주입한다. 관련 파일은 [configmap.yaml](../guestbook/k8s/configmap.yaml)과 [secret.yaml.example](../guestbook/k8s/secret.yaml.example)에 작성했고, 실제 비밀번호가 담긴 `guestbook/k8s/secret.yaml`은 [.gitignore](../.gitignore)에 추가해 추적에서 제외했다.

| 구분 | 설명 | 대표 예시 |
| :--- | :--- | :--- |
| 인코딩 (`Secret`의 `base64`) | 표기 방식만 바꾸며 열쇠 없이 누구나 복구 가능 | `echo -n devops1234 \| base64` |
| 암호화 | 열쇠가 있어야 복호화 가능 | HTTPS(TLS) |
| 해시 | 일방향 지문 생성으로 역연산 불가 | Git 커밋 ID, 비밀번호 해시 |

```bash
# Secret의 base64 값은 누구나 디코딩할 수 있다
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
```

- **작성 주의**: `configmap.yaml`에서 `#16a34a`처럼 `#`이 들어가는 색상 코드나 `"6379"` 같은 숫자 값은 반드시 따옴표로 감싸야 주석 처리나 타입 오류(`expected "string"`)를 피할 수 있다. 또한 `echo devops1234 | base64`처럼 `-n`을 빼면 줄바꿈 문자가 섞여 다른 값이 나온다.
- **주입 방식 2가지**:
  - `envFrom` (`configMapRef`, `secretRef`): 키 이름 그대로 전체 환경변수 주입 ([deployment.yaml](../guestbook/k8s/deployment.yaml))
  - `env` + `valueFrom` (`secretKeyRef`): 특정 키 하나만 골라 주입 ([redis.yaml](../guestbook/k8s/redis.yaml))
- **변경 반영**: 실행 중인 Pod의 환경변수는 자동 갱신되지 않으므로 ConfigMap 수정 후 `kubectl rollout restart deployment guestbook`으로 Pod를 순차 교체해야 한다.

## 4. Redis 배포와 자원 제한
```text
[guestbook Pod x N] --(REDIS_HOST=redis, port=6379)--> [Service: redis (ClusterIP)] --> [redis Pod]
```

[redis.yaml](../guestbook/k8s/redis.yaml)에는 `---` 구분자로 Redis `Deployment`와 외부 노출 없는 `ClusterIP` `Service`를 함께 정의했다. 또한 [deployment.yaml](../guestbook/k8s/deployment.yaml)에 컨테이너 자원 기준을 추가했다.

| 항목 | 설정값 | 초과 시 동작 및 단위 |
| :--- | :--- | :--- |
| `requests` | `memory: "64Mi"`, `cpu: "100m"` | Scheduler가 노드에 Pod를 배치할 때 최소 필요량으로 참고 |
| `limits` | `memory: "128Mi"`, `cpu: "500m"` | 메모리 초과 시 `OOMKilled`로 강제 종료, CPU 초과 시 Throttling(속도 제한) |

CPU `1000m`은 1코어이고, `Mi`(메비바이트)는 $1024^2$ 바이트 기준 단위이다.

## 5. 상태 점검 (Liveness / Readiness Probe)
| Probe 종류 | 확인 경로 | 실패 시 동작 | 목적 |
| :--- | :--- | :--- | :--- |
| `livenessProbe` | `GET /healthz:5000` | 컨테이너를 죽이고 **재시작** | 무한 루프·응답 불능 복구 |
| `readinessProbe` | `GET /readyz:5000` | 재시작 없이 Service **트래픽만 차단** | DB 준비 전·장애 중 요청 유입 방지 |

```bash
# 1. readiness 실패 실험: Redis를 0개로 줄이면 guestbook이 Running 0/1 상태가 된다
kubectl scale deployment redis --replicas=0
kubectl get pods -w
kubectl get endpointslices -l kubernetes.io/service-name=guestbook -o yaml
kubectl scale deployment redis --replicas=1

# 2. liveness 실패 실험: 없는 경로(/devops)로 패치하면 RESTARTS가 증가한다
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'
kubectl describe pod -l app=guestbook | tail -n 15

# 3. YAML 파일 기준(/healthz)으로 원복
kubectl apply -f guestbook/k8s/deployment.yaml
```

롤링 업데이트 중에는 새 Pod가 `readinessProbe`(`/readyz`)를 통과해 `1/1 Running`이 되어야 기존 Pod를 종료하므로 무중단 전환 안정성이 높아진다.

## 6. 트러블슈팅 3단 루틴
```bash
# 1단계: 상태(STATUS, READY, RESTARTS) 확인
kubectl get pods

# 2단계: 맨 아래 Events에서 스케줄링·이미지·Probe 실패 원인 확인
kubectl describe pod <pod이름>

# 3단계: 애플리케이션 실행 오류 및 직전 크래시 로그 확인
kubectl logs <pod이름>
kubectl logs <pod이름> --previous
```

| 증상 | 주요 원인 | 확인 위치 |
| :--- | :--- | :--- |
| `CreateContainerConfigError` | ConfigMap 또는 Secret 이름/키 오타 | `describe pod` Events |
| `ImagePullBackOff` | 이미지 이름·태그 오타 또는 GHCR 비공개 | `describe pod` Events |
| `CrashLoopBackOff` | 앱 실행 오류, 잘못된 env 값, Liveness 실패 반복 | `logs --previous` / `describe pod` |
| `Running 0/1` | `readinessProbe` 실패 (예: Redis 연결 불가 503) | `describe pod` Events / `logs` |

## 7. 혼자 해보기

| 기록할 항목 | 확인한 내용 |
| :--- | :--- |
| Secret `base64 -d`와 안전하지 않은 이유 | Secret은 암호화가 아니라 `base64` 인코딩만 적용되어 `kubectl get secret ... \| base64 -d`로 누구나 원문을 볼 수 있다. 기존 `main` 브랜치에 커밋되어 있던 `guestbook/k8s/secret.yaml`은 `git rm --cached`로 추적에서 제외하고 [.gitignore](../.gitignore)에 등록했으며, 저장소에는 `CHANGE_ME`를 넣은 [secret.yaml.example](../guestbook/k8s/secret.yaml.example)만 남겼다. |
| ConfigMap 변경으로 제목/색 변경 | [configmap.yaml](../guestbook/k8s/configmap.yaml)에서 `APP_TITLE`을 `"이재원(202208175)의 DevOps 방명록"`으로, `THEME_COLOR`를 `"#2563eb"`로 변경해 minikube `NodePort 30090`에서 파란 테마 화면을 직접 확인했다. ([화면 캡처](images/guestbook-configmap.png)) |
| readiness 실패(`0/1`)와 liveness 실패(`RESTARTS` 증가) | `kubectl scale deployment redis --replicas=0` 실행 시 `guestbook` Pod가 `0/1 Running`으로 전환되고 `replicas=1` 복구 시 `1/1 Running`으로 돌아오는 것을 확인했다. 또한 `livenessProbe` 경로를 `/devops`로 패치하자 `RESTARTS`가 `1`로 증가(`0/1 Terminating` 포함)했고, `kubectl apply -f guestbook/k8s/deployment.yaml`로 `/healthz` 복구 후 `1/1 Running (RESTARTS 0)`로 정상화되었다. |
| 트러블슈팅 3단 루틴 | `1. kubectl get pods`로 이상 Pod와 상태(`READY`, `RESTARTS`)를 찾고 → `2. kubectl describe pod` 하단 `Events`에서 인프라/설정/Probe 오류를 확인하며 → `3. kubectl logs (--previous)`로 앱 내부 예외를 확인한다. |
