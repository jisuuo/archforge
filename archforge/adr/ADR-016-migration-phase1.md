# ADR-016: Migration Phase 1 — WAS 시작 시 실행, SQL은 jar 안

- 상태: Accepted
- 날짜: 2026-12-02

## 배경

스키마는 Flyway SQL 마이그레이션으로 관리하기로 했다(ADR-008). Migration SQL의 위치는 ADR-015에서 이 주제로 넘겼다. [Migration 발전 방향](../migration-direction.md)에 따라 Phase 1(Application Startup Migration)부터 시작하므로, Phase 1의 실행 방식과 SQL 위치를 정해야 했다.

## 검토한 대안

| 대안 | 내용 | 결과 |
| -- | -- | -- |
| **(A) WAS 시작 시 실행, SQL은 jar 안** | `apps/was/src/main/resources/db/migration/`. Spring Boot가 시작할 때 Flyway 실행 | **채택** |
| (B) WAS 시작 시 실행, SQL은 jar 밖 | `deploy/was/migration/`을 컨테이너에 연결하고 경로를 설정 | 채택 안 함. SQL만 따로 바꿔 넣을 수 있어 코드와 스키마 버전이 어긋날 수 있음. Phase 2를 미리 준비하는 셈임 |
| 독립 실행 (Phase 2) | Migration을 WAS와 별도 프로세스로 실행 | 채택 안 함. 발전 방향에 따라 Phase 1의 문제를 먼저 겪은 뒤 검토 |

## 결정

- Migration은 WAS(Spring Boot)가 시작할 때 Flyway가 실행한다.
- Migration SQL은 `apps/was/src/main/resources/db/migration/`에 둔다. SQL은 jar에 포함되어 배포 묶음(ADR-013)으로 전달된다.

**책임 경계 (Phase 1)**

| 책임 | 위치 |
| -- | -- |
| Migration SQL 작성 | 개발 (`apps/was`) |
| Migration 산출물 관리 | jar 안 → 배포 묶음 |
| Migration 실행 | WAS 프로세스 (시작 시) |
| 변경 성공 여부 검증 | WAS 시작 성공 여부, `flyway_schema_history` |
| 애플리케이션 Runtime | WAS 프로세스 (Migration 실행과 같은 프로세스) |

- DB 계정과 권한은 이 ADR의 결정이 아니다. 별도 주제로 정한다.

## 근거

- Phase 1의 목적은 Migration 실행과 Runtime이 결합된 상태의 문제를 실제로 겪어 보는 것이다. (A)가 결합을 가장 그대로 보여 준다.
- 코드와 스키마가 jar 하나에 묶여 버전이 어긋날 수 없다. ADR-013의 "하나의 버전" 원칙과 맞는다.
- WAS → DB 경로(ADR-010)를 그대로 쓰므로 새 네트워크 경로가 생기지 않는다.
- Spring Boot의 기본 위치라 설정이 필요 없다.

## 트레이드오프

- Migration이 실패하면 WAS가 시작되지 않는다. 컨테이너 재시작 정책에 따라 재시작과 실패가 반복될 수 있다.
- Migration 실행 시간만큼 WAS 시작이 늦어진다.
- SQL을 고치려면 jar를 다시 빌드해야 한다.
- Phase 2로 가면 SQL을 jar 밖으로 꺼내야 한다.

## 다시 검토할 때

- Phase 1 장애 실험(Migration 실패, 시작 지연, 버전 불일치)의 관측 결과로 Phase 2 필요 여부를 판단할 때

## 검증

- 예상 효과: 빈 DB에서 WAS를 시작하면 테이블과 `flyway_schema_history`가 생기고, 다시 시작하면 Migration이 중복 실행되지 않는다.
- 실제 검증 결과: 아직 없음.

## 관련

- [ADR-008](ADR-008-tech-stack.md), [ADR-010](ADR-010-vm2-zones.md), [ADR-013](ADR-013-phase1-build-deploy-boundary.md), [ADR-015](ADR-015-project-structure.md), [Migration 발전 방향](../migration-direction.md)
