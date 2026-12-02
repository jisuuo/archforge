# Dugout

> 내가 개발하거나 인계받은 프로젝트를 한곳에서 관리하는 개발 관리 도구 (developer portal)

이 저장소는 두 가지를 함께 담습니다.

1. **Dugout**: 내가 만들고 싶은 서비스
2. **ArchForge**: Dugout을 대상으로 아키텍처를 설계하고 장애를 실험하는 학습 프로젝트

## 1. 서비스: Dugout

인계받은 프로젝트의 문서가 여기저기 흩어져 있어 필요한 정보를 찾기 어려웠고, AI에게 맥락을 줄 때마다 문서를 다시 모아야 해서 시간과 토큰이 낭비되었습니다. Dugout은 프로젝트의 정보와 문서를 한곳에 모아 사람과 AI가 빠르게 찾아 쓰게 합니다.

- **줄이려는 것**: 사람이 프로젝트 정보를 찾는 시간, AI에게 프로젝트 맥락을 제공하는 데 드는 시간과 토큰
- **대상 사용자**: 첫 사용자는 본인, 이후 팀 단위로 확장
- **장기 비전**: 개인과 팀이 모두 쓰는 도구, 오픈소스 공개와 상용화 지향
- **1주차 범위**: 프로젝트 카탈로그(등록, 목록 조회, 상세 조회)를 Web / WAS / DB 3-Tier로 구성

자세한 내용은 [서비스 개요](docs/service-overview.md)를 참고하세요. 이름의 유래는 [ADR-014](archforge/adr/ADR-014-service-name.md)에 있습니다.

## 2. 아키텍처 학습: ArchForge

> Architecture forged through failure.
>
> 장애를 통해 검증하고, 근거를 통해 발전시키는 아키텍처.

ArchForge는 Dugout의 아키텍처를 직접 설계하고, 소프트웨어에서 발생하는 장애를 재현·분석한 뒤, 그 결과를 근거로 아키텍처를 개선하는 실습 프로젝트입니다.

서비스 구현이나 인프라 구축 자체가 목표가 아닙니다. 소프트웨어 코드가 하드웨어, 운영체제, 네트워크, 데이터베이스에 어떻게 의존하는지 이해하고, 각 영역의 문제가 소프트웨어에 어떤 영향을 미치는지 직접 검증하는 것이 목표입니다.

### 답하고 싶은 질문

- 왜 이러한 아키텍처를 선택했는가?
- 각 구성 요소는 무엇을 책임지는가?
- 어떤 조건에서 문제가 발생하는가?
- 어떤 근거를 통해 장애 원인을 확인할 수 있는가?
- 장애를 경험한 이후 어떤 설계 개선이 필요한가?

### 첫 번째 프로젝트: 3-Tier Architecture

Dugout을 3-Tier Architecture로 구성하고, 통합 모니터링 환경에서 소프트웨어에 나타나는 장애를 분석합니다. 비즈니스 기능은 최소화하고 아키텍처 설계와 장애 분석에 집중합니다.

### 진행 과정

```mermaid
flowchart LR
    A["요구사항 정의"] --> B["공동 설계 및 승인"] --> C["구현"] --> D["정상 동작 검증"]
    D --> E["장애 재현 및 분석"] --> F["개선 설계 및 ADR"] --> G["개선 구현 및 재실험"]
    G -->|추가 개선| F
    G -->|검증 완료| H["결과물 및 기술 블로그"]
```

### 장애 실험 후보

장애는 인프라 자체가 아니라 **소프트웨어에서 관찰되는 증상**을 기준으로 구성합니다. 아래는 확정된 요구사항이 아닌 실험 후보입니다.

| ID      | 소프트웨어에서 관찰되는 증상           | 원인 후보 및 학습 대상               |
| ------- | ------------------------- | --------------------------- |
| EXP-001 | 외부 API Connection Timeout | Firewall, NAT, Routing      |
| EXP-002 | Connection Refused        | Listening Port, TCP 연결 거부   |
| EXP-003 | 외부 API Read Timeout       | 응답 경로, 외부 시스템 지연            |
| EXP-004 | HTTP 502 / 504            | Reverse Proxy, Upstream     |
| EXP-005 | 특정 API 호출 이후 다른 API까지 지연  | Thread Pool, 자원 공유          |
| EXP-006 | DB 조회 요청이 계속 대기           | Connection Pool, DB Lock    |
| EXP-007 | 요청량 증가에 따른 응답 지연          | CPU, Memory, Socket, Thread |
| EXP-008 | 재시도 이후 중복 데이터 생성          | Timeout, Retry, 멱등성         |

### 확정된 의사결정

| ID      | 의사결정                               | 상태       |
| ------- | ---------------------------------- | -------- |
| ADR-001 | 로컬 Linux VM + Docker 환경            | Accepted |
| ADR-002 | 단일 Linux VM + 컨테이너 분리              | Superseded by ADR-009 |
| [ADR-003](archforge/adr/ADR-003-service-direction.md) | 서비스 방향: 내 프로젝트를 관리하는 개발 관리 도구 | Accepted |
| [ADR-004](archforge/adr/ADR-004-project-as-management-unit.md) | 관리 단위는 프로젝트, 1주차 프로젝트 카탈로그 항목 | Accepted |
| [ADR-005](archforge/adr/ADR-005-document-link-partial-success.md) | 문서 링크 저장 규칙: 일부 성공 허용 | Accepted |
| [ADR-006](archforge/adr/ADR-006-tier-responsibilities.md) | Tier별 책임: Web은 정적 리소스와 reverse proxy | Accepted |
| [ADR-007](archforge/adr/ADR-007-integrity-split-was-db.md) | 정합성 규칙 분담: WAS는 검증, DB는 최종 보장 | Accepted |
| [ADR-008](archforge/adr/ADR-008-tech-stack.md) | 1주차 기술 스택: Spring Boot, PostgreSQL, Flyway, JPA, React+TS, Nginx | Accepted |
| [ADR-009](archforge/adr/ADR-009-vm-topology.md) | VM 구성: 실험 VM과 서비스 VM 분리(UTM Shared), 단계적 도입 | Accepted |
| [ADR-010](archforge/adr/ADR-010-vm2-zones.md) | VM 2 Zone 경계: Management/DMZ/Application/Data, Docker 네트워크 2개 | Accepted |
| [ADR-011](archforge/adr/ADR-011-week1-scope.md) | 1주차 구현 범위, Observability는 로그 형식 정리까지 | Accepted |
| [ADR-012](archforge/adr/ADR-012-vm2-os-resources.md) | VM 2 OS(Ubuntu Server LTS)와 자원(vCPU 2, 4GB, 20GB) | Accepted |
| [ADR-013](archforge/adr/ADR-013-phase1-build-deploy-boundary.md) | Phase 1 빌드·배포 경계: Host 빌드, 배포 묶음 전달, 비밀값은 VM 2에만 | Accepted |
| [ADR-014](archforge/adr/ADR-014-service-name.md) | 서비스 이름 Dugout, 저장소·폴더 이름 dugout | Accepted |
| [ADR-015](archforge/adr/ADR-015-project-structure.md) | 저장소 구조(apps/deploy/scripts/docs/archforge), Java 패키지 기능별 + 내부 계층 | Accepted |
| [ADR-016](archforge/adr/ADR-016-migration-phase1.md) | Migration Phase 1: WAS 시작 시 Flyway 실행, SQL은 jar 안 | Accepted |

그 밖의 DB 계정·권한, 배포 세부 사항(버전 식별, 전달, VM 2 디렉터리, 이미지 구성), Transaction 경계, Observability 구성 등은 아직 정하지 않았으며 공동 설계를 통해 결정합니다.

## 현재 단계

**DB 계정과 권한 설계**

그다음 [ADR-011](archforge/adr/ADR-011-week1-scope.md)의 구현 범위 순서대로 구현합니다. 남은 설계(배포 세부 사항, Transaction 경계)는 해당 구현 단계에 이르렀을 때 정합니다.

## 문서

- [인프라 설계 방향](archforge/infra-direction.md): 실험 인프라의 방향, 설계·실험 진행 원칙
- [빌드·배포 발전 방향](archforge/build-deploy-direction.md): Phase 1~4 빌드·배포 발전 방향
- [Migration 발전 방향](archforge/migration-direction.md): Phase 1~5 DB Schema Migration 발전 방향
- [발전 후보](archforge/evolution-candidates.md): 확정되지 않은 미래 단계 후보
- [서비스 개요](docs/service-overview.md): Dugout의 목적, 해결하려는 문제, 성공 기준
- [archforge.md](archforge/archforge.md): 프로젝트 목적, 공동 설계 원칙, 장애 분석 원칙, ADR 관리 원칙 등 전체 진행 규칙
