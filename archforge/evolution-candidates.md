# 발전 후보

> 확정된 결정이 아니다. 해당 단계에서 실제 문제와 요구사항을 근거로 다시 검토하며, 승인된 것만 ADR로 기록한다.

## RAG 데이터 접근 (17~20주차 예정)

- 출처: ADR-008 논의 (2026-12-02)
- 방향: 도메인 데이터 접근은 JPA(ADR-008)로 두고, RAG(임베딩 대량 저장, 유사도 검색)에서는 JdbcTemplate과 JPA native query 중 **하나만** 사용한다. 둘을 함께 쓰지 않는다.
- 고려 사항
  - JdbcTemplate: `batchUpdate`로 대량 저장에 유리하고, 유사도 점수 같은 엔티티가 아닌 결과를 매핑하기 쉽다. pgvector JDBC 라이브러리를 그대로 쓸 수 있다.
  - JPA native query: JPA 안에서 처리할 수 있지만, 벡터 타입 지원을 Hibernate에 따로 붙여야 하고 대량 저장에 불리하다.
  - 도메인(JPA)과 RAG(SQL 직접 사용)를 같은 트랜잭션에서 섞으면, flush되지 않은 JPA 변경이 SQL 쪽에서 보이지 않을 수 있다.

## 빌드·배포 Phase 2~4

- 출처: [빌드·배포 발전 방향](build-deploy-direction.md)
- Phase 2: CI Build + Artifact Management
- Phase 3: CI Image Build + Container Registry
- Phase 4: CI/CD + Runtime
- 각 단계는 이전 단계에서 실제로 겪은 문제와 한계를 근거로 도입 여부를 논의한다.
