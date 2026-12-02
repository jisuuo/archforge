# ADR-013: Phase 1 빌드·배포 책임 경계 — Host 빌드, 배포 묶음 전달

- 상태: Accepted
- 날짜: 2026-12-02

## 배경

[빌드·배포 발전 방향](../build-deploy-direction.md)에 따라 Phase 1(Host Build + Manual Deployment)부터 시작한다. Phase 1에서는 Build 책임이 Host에, Image Build와 Runtime 책임이 VM 2에 있으므로, 두 책임 사이에서 무엇이 경계를 넘는지 정해야 했다. 이것이 정해져야 버전 식별, 전달 방법, VM 2 보관 정책을 정할 수 있다.

## 검토한 대안

| 대안 | 넘기는 것 | 결과 |
| -- | -- | -- |
| VM 2 안에서 빌드 | 소스 코드 | 채택 안 함. VM 2에 Node, Gradle 캐시가 쌓이고 빌드가 VM 2 자원을 씀 |
| (A) 앱 산출물만 | jar, dist | 채택 안 함. 산출물과 실행 정의의 버전이 따로 놂 |
| **(B) 배포 묶음** | jar, dist, 실행 정의, 실행 설정을 하나의 버전으로 | **채택** |
| (C) 저장소 clone + 산출물 | VM 2가 git에서 실행 정의를 받고, Host가 jar와 dist를 전달 | 채택 안 함. 두 경로의 커밋이 어긋날 수 있고, VM 2에 git 접근 경로가 필요함 |

## 결정

| 책임 | 위치 | 내용 |
| -- | -- | -- |
| Build | Host | Gradle로 jar, Vite로 dist 생성. VM 2는 소스를 컴파일하지 않음 |
| 묶음 생성 | Host | jar + dist + 실행 정의(Dockerfile, compose, nginx.conf) + 실행 설정을 하나의 버전으로 묶음 |
| 전달 | Host → VM 2 | Management Zone(SSH)을 통해 전달 (ADR-010) |
| Image Build | VM 2 | 묶음으로 실행용 이미지 생성 (Host Docker 미사용, ADR-009) |
| Runtime, 비밀값 | VM 2 | 컨테이너 실행. 비밀값은 VM 2에만 둠 |

- **실행 설정**(컨테이너 구성, 네트워크, 포트, 라우팅, 요청 제한, 프로파일, JVM 옵션, 로그 형식)은 묶음에 포함한다.
- **비밀값**(DB 비밀번호 등)은 묶음에 넣지 않는다. 묶음에는 필요한 비밀값의 이름 목록만 넣는다.
- Phase 2~4는 이 ADR의 결정이 아니다. [발전 후보](../evolution-candidates.md)에 둔다.
- 버전 식별 방법, 전달 도구, VM 2 디렉터리 구조와 보관 정책, 실행용 이미지 구성은 이후 하나씩 정한다.

## 근거

- 프로그램과 실행 방법을 하나의 버전으로 묶어야, 장애가 발생했을 때 같은 환경으로 재현해 확인할 수 있다.
- 재현에 필요한 것은 비밀값의 값이 아니라 어떤 비밀값이 있었는가이다. 비밀값을 묶음에 넣으면 묶음을 보관·전달할 때마다 노출 범위가 넓어진다.
- VM 2에 빌드 도구와 캐시가 쌓이지 않아 디스크(ADR-012)와 CPU를 Runtime에 쓸 수 있다.

## 트레이드오프

- 빌드 결과가 Host 개발 환경(JDK, Node 버전 등)에 의존한다. Phase 2 검토 대상이다.
- 묶음을 만드는 절차가 추가된다.
- 이미지 빌드는 여전히 VM 2에서 하므로 VM 2에 Docker 이미지와 빌드 캐시가 쌓인다. Phase 3 검토 대상이다.
- 비밀값이 묶음 밖에 있으므로, 재현 시 비밀값은 VM 2에서 따로 준비해야 한다.

## 검증

- 실제 검증 결과: 아직 없음.

## 관련

- [ADR-008](ADR-008-tech-stack.md), [ADR-009](ADR-009-vm-topology.md), [ADR-010](ADR-010-vm2-zones.md), [ADR-012](ADR-012-vm2-os-resources.md), [빌드·배포 발전 방향](../build-deploy-direction.md)
