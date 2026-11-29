# DevOps 수업 정리(202208175 이재원)


| 주차 | 내용 |
| :--- | :--- |
| [2주차](week02/README.md) | 실습 환경 구축과 버전 관리 |
| [3주차](week03/README.md) | 셸 스크립트와 Ollama 연동 |
| [4주차](week04/README.md) | 네트워크와 웹 서버, 포트 충돌 |
| [5주차](week05/README.md) | Docker 실행 환경과 nginx 실습 |
| [6주차](week06/README.md) | Dockerfile과 이미지 빌드 |
| [7주차](week07/README.md) | Compose, Redis, nginx와 web 확장 |
| [14주차 개인 프로젝트](project/README.md) | 방명록 DevOps 전체 파이프라인 완주 기록 |

## 주요 프로젝트 구성 파일
- 애플리케이션 & Docker / Compose: [`guestbook/`](guestbook/)
- Kubernetes 매니페스트 (ConfigMap, Deployment, Service, Redis): [`guestbook/k8s/`](guestbook/k8s/)
- GitHub Actions CI 워크플로: [`.github/workflows/build.yml`](.github/workflows/build.yml)
- Argo CD GitOps 설정: [`argocd-application.yaml`](argocd-application.yaml)
