# ArchForge — DB Schema Migration의 점진적 발전 방향

## 1. 설계 목적

DB Schema Migration 역시 처음부터 완성된 운영 환경을 구축하지 않고, 실제 문제를 경험하고 개선하면서 점진적으로 발전시킨다.

단순히 Flyway 사용법을 익히는 것이 아니라 다음 내용을 이해하는 것이 목적이다.

- 애플리케이션 실행 책임과 DB 구조 변경 책임의 차이
- 애플리케이션과 DB Schema 사이의 의존성
- Migration 실행 시점에 따른 장애 영향 범위
- DB 접근 권한의 책임 경계
- 스키마 변경에 따른 자원 사용 및 Lock 발생
- 배포와 롤백 시 발생하는 호환성 문제

## 2. 점진적 발전 방향

아래 단계는 미래 발전 방향이며, 현재 모든 단계를 구현해야 하는 요구사항이 아니다.

### Phase 1. Application Startup Migration

초기에는 Spring Boot가 시작될 때 Flyway를 통해 DB Schema Migration을 수행하는 방식을 우선 검토한다.

실행 흐름:

애플리케이션 배포
→ Spring Boot 시작
→ Flyway Migration
→ Migration 성공
→ 애플리케이션 정상 실행

이 단계에서는 애플리케이션 시작과 DB Schema 변경이 결합되어 있다.

다음 문제를 실제 실험을 통해 이해한다.

- Migration 실패 시 애플리케이션 시작 실패
- Migration 실행 시간에 따른 서비스 시작 지연
- 애플리케이션과 DB Schema 버전 불일치
- 애플리케이션 재시작 시 Migration 동작
- Flyway의 변경 이력 및 중복 실행 방지 원리

해당 문제를 미리 해결하지 않는다.

먼저 정상 동작을 확인하고, 장애를 재현한 뒤 관측 결과를 바탕으로 개선 방향을 논의한다.

### Phase 2. Independent Migration

애플리케이션 시작과 DB Schema 변경이 결합되어 발생하는 문제를 분석한다.

필요하다고 판단되면 Migration 실행 책임을 애플리케이션에서 분리한다.

실행 흐름:

독립적인 Migration 실행
→ DB Schema 변경 성공 여부 확인
→ 기존 서비스 영향 확인
→ 신규 애플리케이션 배포
→ Runtime 시작

Migration이 실패한 경우 신규 애플리케이션 배포를 진행하지 않는 방향을 검토한다.

다음 내용을 중심으로 학습한다.

- DB 변경 책임과 애플리케이션 실행 책임의 분리
- Migration 실행 시점 제어
- Migration 실패와 애플리케이션 장애의 구분
- 기존 서비스에 대한 장애 영향 범위
- 독립적인 Migration 실행의 운영 비용

Migration 실행 주체, 실행 환경, 네트워크 접근 방법 및 구체적인 실행 방식은 나와 논의한 후 결정한다.

### Phase 3. Database Permission Separation

애플리케이션의 DB 사용 권한과 DB 구조 변경 권한을 분리하는 방향을 검토한다.

Application Account:

- 비즈니스 로직에 필요한 데이터 조회 및 변경
- 불필요한 DB 구조 변경 권한 제한

Migration Account:

- 승인된 DB Schema 변경 수행
- Migration 이력 관리에 필요한 권한

다음 내용을 학습한다.

- 최소 권한 원칙
- DDL과 DML의 차이
- PostgreSQL의 Role 및 Object Ownership
- 애플리케이션 침해 시 DB 구조 변경 권한에 따른 영향 범위
- Migration 계정의 접근 통제 및 비밀값 관리

단, 권한 분리가 초기 단계부터 필수적인 보안 요구사항이라면 해당 결정을 앞당길 수 있다. 이 경우에도 반드시 나와 논의한다.

### Phase 4. Deployment Pipeline Migration

빌드 및 배포 아키텍처가 CI/CD 환경으로 발전하는 시점에 Migration을 독립적인 배포 단계로 구성하는 방식을 검토한다.

예상 흐름:

CI Build 및 Test
→ 배포 산출물 생성
→ Migration 실행
→ 변경 결과 검증
→ 애플리케이션 배포
→ Health Check

다음 내용을 중심으로 학습한다.

- Migration과 애플리케이션 배포 순서
- Migration 실패 시 배포 중단
- 동일한 Migration의 중복 실행 제어
- 애플리케이션 버전과 Schema 버전 추적
- 배포 실패 시 복구 전략

현재 단계에서 CI/CD 또는 자동화된 Migration 시스템을 선제적으로 구현하지 않는다.

### Phase 5. Schema Compatibility and Expand-Contract

DB Schema 변경이 기존 애플리케이션과 호환되지 않는 문제를 분석한다.

필요한 경우 Expand-Contract 패턴을 검토한다.

예상 흐름:

기존 애플리케이션 실행
→ 기존 구조를 유지하면서 신규 Schema 추가
→ 신규 애플리케이션 배포 및 필요한 데이터 이전
→ 기존 구조에 대한 의존성 제거 확인
→ 불필요한 기존 Schema 제거

다음 내용을 학습한다.

- 하위 호환성(Backward Compatibility)
- 애플리케이션과 DB Schema의 독립적인 발전
- 데이터 Migration
- 애플리케이션 롤백과 DB 복구의 차이
- 무중단 배포에서의 Schema 변경
- 파괴적인 Schema 변경의 위험성

Expand-Contract는 특정 단계 이후에만 사용할 수 있는 기술이 아니다. 호환성 문제가 발생하거나 요구사항이 생기는 시점에 별도로 논의한다.

## 3. 책임 경계 분석

각 단계에서 다음 책임이 어디에 존재하는지 명확하게 구분한다.

- Migration SQL 작성 책임
- Migration 산출물 관리 책임
- Migration 실행 책임
- DB Schema 변경 권한 관리 책임
- 변경 성공 여부 검증 책임
- 애플리케이션 배포 책임
- 애플리케이션 Runtime 책임
- 데이터 복구 책임

책임을 분리할 때 반드시 별도의 물리 서버가 필요한 것은 아니다.

같은 VM에서 실행하더라도 프로세스, 실행 시점, 권한 및 실패 처리 방식에 따라 책임을 분리할 수 있다.

## 4. 장애 실험 및 자원 관측

Migration과 관련된 장애를 실험 후보로 관리한다.

- 잘못된 Migration SQL로 인한 실행 실패
- Migration 지연으로 인한 애플리케이션 시작 지연
- Schema 버전 불일치로 인한 SQL 오류
- DDL 실행 중 발생하는 DB Lock
- 대용량 인덱스 생성에 따른 CPU 및 Disk I/O 증가
- 기존 애플리케이션과 호환되지 않는 Schema 변경
- 애플리케이션 롤백 이후 DB Schema 불일치
- Migration 실행 중 프로세스 중단

각 실험에서는 필요한 범위에서 다음 항목을 관측한다.

- Migration 실행 시간
- 애플리케이션 시작 시간
- DB CPU 및 Memory 사용량
- Disk I/O
- DB Lock 및 Lock Wait
- Connection Pool 상태
- HTTP 응답 시간
- 오류율
- 애플리케이션 및 DB 로그

Migration을 별도로 실행하더라도 DB 자체에서 소비되는 자원이 반드시 감소하는 것은 아니라는 점을 고려한다.

책임 분리를 통해 얻는 효과와 실제 자원 사용량의 변화를 구분하여 분석한다.

## 5. 실험 및 개선 절차

각 장애 실험은 다음 순서로 진행한다.

1. 기존 설계 및 정상 동작 확인
2. 장애 시나리오 논의
3. 장애 발생 조건 정의
4. 장애 발생
5. Observability를 통한 상태 관측
6. 근본 원인 분석
7. 개선 설계 대안 제시
8. 책임 경계 및 Trade-off 분석
9. 나와 설계 논의
10. 승인된 결정만 ADR에 기록
11. 승인된 범위만 구현
12. 동일한 조건에서 재실험
13. 개선 전후 비교 및 결과 산출물 기록

DB 데이터 삭제 또는 파괴적인 Schema 변경 실험은 격리된 실험 데이터와 복구 수단을 확보한 상태에서 진행한다.

실제로 측정하지 않은 결과를 만들어내지 않는다.

## 6. ADR 및 학습 산출물

각 설계 결정에서 다음 내용을 기록한다.

- 기존 아키텍처
- 발생한 문제 및 장애
- 관측 데이터
- 기존 책임 경계
- 검토한 대안
- 변경된 책임 경계
- 선택 이유 및 Trade-off
- 자원 사용량 변화
- 장애 영향 범위 변화
- 개선 전후 결과
- 남아 있는 한계

미래 발전 방향은 확정된 ADR과 구분하여 관리한다.

블로그 작성 시 단순한 Flyway 구축 방법이 아니라, 왜 Migration 책임을 분리하게 되었는지 실제 문제와 개선 결과를 근거로 설명할 수 있어야 한다.

## 7. 지금 진행할 사항

기존 ArchForge 문서와 ADR을 먼저 확인한다.

특히 다음 설계 결정과의 관계를 검토한다.

- Build와 Runtime의 책임 분리
- 빌드 및 배포의 점진적 발전 방향
- 배포 묶음 관리 방식
- Service VM의 책임
- Data Zone 및 네트워크 접근 정책

기존 ADR과 충돌한다면 임의로 수정하지 말고 나에게 설명한다.

현재는 Phase 1을 우선 검토하되, 구체적인 Migration 실행 방식과 DB 접근 권한은 나와 논의한 후 확정한다.

Phase 2~5를 선제적으로 구현하지 않는다.

지금 결정해야 하는 설계 사항 하나만 제시하고, 해당 개념의 동작 원리와 책임 경계, 선택 기준 및 Trade-off를 쉽게 설명한다.

내 승인 없이 설계를 확정하거나 구현하지 않는다.
