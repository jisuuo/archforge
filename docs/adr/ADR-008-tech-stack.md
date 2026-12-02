# ADR-008: 1주차 기술 스택

- 상태: Accepted
- 날짜: 2026-12-02

## 배경

ADR-006(Tier별 책임)과 ADR-007(정합성 규칙 분담)을 구현할 기술을 정해야 했다. 후보 기술은 모두 사용 경험이 있어 익숙함은 선택 기준이 되지 않았고, 요구사항과 장기 계획(17~20주차 RAG, 장애 관측)에 맞는지를 기준으로 골랐다.

## 결정

| 항목       | 선택                          | 비고 |
| -------- | --------------------------- | -- |
| WAS      | Spring Boot                 | 과제 조건 |
| DB       | PostgreSQL                  | |
| 스키마 관리   | Flyway (SQL 마이그레이션)          | JPA 자동 생성(`ddl-auto`)을 쓰지 않음 |
| 도메인 데이터 접근 | Spring Data JPA             | |
| 화면       | React + TypeScript + Vite   | 기능 호출이 가능한 기본 화면만 |
| Web 서버   | Nginx                       | |
| 빌드 도구    | Gradle                      | |
| Java     | 21 (LTS)                    | |

- 각 기술의 버전은 구현 시점의 최신 안정 버전을 확인하여 이 ADR에 추가한다.
- **RAG 데이터 접근(방향만 기록)**: JdbcTemplate과 JPA native query 중 하나만 사용한다. 둘을 함께 쓰지 않는다. 최종 선택은 RAG 설계 시 다시 검토한다.

## 검토한 대안

| 항목 | 대안 | 결과 |
| -- | -- | -- |
| DB | MySQL | 채택 안 함 |
| DB 접근(도메인) | JdbcTemplate | 채택 안 함. 1주차 기능에 JdbcTemplate이 꼭 필요한 기능이 없음 |
| 스키마 관리 | JPA `ddl-auto`, `schema.sql` | 채택 안 함 |
| 화면 | 순수 HTML + JS | 채택 안 함 |
| 화면 언어 | JavaScript | 채택 안 함 |
| RAG 데이터 접근 | JdbcTemplate과 native query 병행 | 채택 안 함. 같은 역할의 도구가 둘이면 사용 기준과 코드 스타일이 갈림 |

## 근거

- **PostgreSQL**
  - pgvector 확장으로 RAG 단계에서 같은 DB 안에서 벡터 검색이 가능하다.
  - 관측 수단(`pg_stat_activity`, `pg_locks` 등)이 장애 분석(`archforge.md` 8.3)에 쓰인다.
  - 대소문자를 무시하는 UNIQUE(ADR-007)를 `lower(name)` 표현식 인덱스로 스키마에 명시할 수 있다.
- **Flyway**: 표현식 UNIQUE 인덱스는 JPA 어노테이션으로 표현할 수 없으므로 스키마를 SQL로 관리해야 하고, 변경 이력도 남긴다.
- **JPA(도메인)**: 1주차 기능이 모두 CRUD라 코드가 가장 적다.
- **React + TypeScript**: 이후 기능 확장을 고려한 선택. 빌드 결과는 정적 파일이므로 ADR-006(Web이 정적 리소스 제공)과 맞는다.
- **Nginx**: 정적 파일 제공, reverse proxy, 요청 제한(크기·횟수·타임아웃)을 설정만으로 처리할 수 있다.

## 트레이드오프

- **JPA는 SQL을 flush 시점에 보낸다.** 이름 중복 같은 DB 제약 위반을 그 자리에서 잡으려면 `saveAndFlush()`를 써야 한다. 실제 SQL은 로그로 확인해야 한다.
- **PostgreSQL은 트랜잭션 안에서 SQL 하나가 실패하면 트랜잭션 전체가 중단된다.** ADR-005(일부 성공)를 구현할 때 Transaction 경계를 설계해야 한다(WAS 사전 검증, savepoint, 링크별 트랜잭션 등).
- **React는 빌드 단계가 추가된다.** Node 빌드 후 결과물을 Web 이미지에 넣어야 하고, 로컬 개발 시 개발 서버가 `/api`를 WAS로 넘기도록 설정해야 한다. 마감까지 시간이 짧아 화면 범위를 최소로 유지해야 한다.
- 도메인(JPA)과 RAG(SQL 직접 사용)를 같은 트랜잭션에서 섞으면, flush되지 않은 JPA 변경이 SQL 쪽에서 보이지 않을 수 있다.

## 검증

- 실제 검증 결과: 아직 없음.

## 관련

- [ADR-005](ADR-005-document-link-partial-success.md), [ADR-006](ADR-006-tier-responsibilities.md), [ADR-007](ADR-007-integrity-split-was-db.md)
