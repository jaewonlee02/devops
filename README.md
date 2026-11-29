# DevOps 수업 정리(202208175 이재원)


| 주차 | 내용 |
| :--- | :--- |
| [2주차](week02/README.md) | 실습 환경 구축과 버전 관리 (가상화, WSL2, 리눅스, Git/GitHub) |
| [3주차](week03/README.md) | 셸 스크립트와 Ollama + Qwen3 연동 |
| [4주차](week04/README.md) | 자동화와 협업(PR·Conflict), 네트워크와 웹 서버 포트 충돌 |
| [5주차](week05/README.md) | Docker 실행 환경, nginx 실습, GitHub Issue 워크플로 |
| [6주차](week06/README.md) | Dockerfile, 레이어 캐시, ghcr.io 이미지 빌드 및 공유 |
| [7주차](week07/README.md) | Docker Compose, Redis 볼륨, `.env`, healthcheck, nginx + web 확장 |
| 8주차 | 중간고사 기간 (별도 실습 폴더 없음) |
| [9주차](week09/README.md) | 쿠버네티스 기초, 선언형 조정 루프, Deployment 자가 치유 |
| [10주차](week10/README.md) | 쿠버네티스 YAML 배포, Service(NodePort), 롤링 업데이트/롤백, 도구 선택 기준 |
| [11주차](week11/README.md) | ConfigMap/Secret, Redis 연동, resources, Liveness/Readiness Probe, 트러블슈팅 |
| [12주차](week12/README.md) | GitHub Actions CI(`ruff`, `unittest`, 멀티 아키텍처 GHCR 푸시)와 브랜치 보호 |
| [13주차](week13/README.md) | GitOps(Argo CD), 배포 전략 4종 + A/B 테스트, Prometheus/Grafana 모니터링 |
| [14주차 개인 프로젝트](project/README.md) | 방명록 DevOps 전체 파이프라인 완주 기록 및 3분 발표 정리 |

## 주요 프로젝트 구성 파일
- 애플리케이션 & Docker / Compose: [`guestbook/`](guestbook/)
- Kubernetes 매니페스트 (ConfigMap, Deployment, Service, Redis): [`guestbook/k8s/`](guestbook/k8s/)
- GitHub Actions CI 워크플로: [`.github/workflows/build.yml`](.github/workflows/build.yml)
- Argo CD GitOps 설정: [`argocd-application.yaml`](argocd-application.yaml)
