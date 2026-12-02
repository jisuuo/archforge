# 참고 자료: Backstage 기능 조사

> 조사일: 2026-12-02 / 기준: Backstage 공식 문서 Stable v1.57.0
>
> 설계 결정이 아니라 참고 자료다. 확인하지 못한 내용은 [미확인]으로 표시한다.

## 1. 핵심 기능

| 기능                 | 푸는 문제                    | 하는 일                                         |
| ------------------ | ------------------------ | -------------------------------------------- |
| Software Catalog   | 소유자가 불명확한 소프트웨어          | 서비스, 라이브러리, 웹사이트, 인프라 등의 메타데이터와 소유자를 한곳에서 관리 |
| Software Templates | 새 프로젝트 구조의 비표준화          | 템플릿 입력 → 저장소 생성 → 카탈로그 등록을 자동 처리             |
| TechDocs           | 문서 작성, 탐색, 유지의 어려움       | 코드 옆 Markdown을 포털 안에서 문서 사이트로 제공 (docs-like-code) |
| Search             | 정보 분산                    | 카탈로그, TechDocs 등을 통합 검색. 검색 엔진 교체 가능          |
| Kubernetes         | 서비스 상태 파악의 어려움           | 클러스터 내 서비스 상태를 소유자 관점에서 표시                   |
| Plugins            | 조직별 요구 차이                | 프론트엔드·백엔드 플러그인으로 기능 확장                       |

## 2. Software Catalog

### 엔티티 종류

| 분류 | 종류             | 의미                              |
| -- | -------------- | ------------------------------- |
| 핵심 | Component      | 소프트웨어 단위 (서비스, 웹사이트, 라이브러리)     |
| 핵심 | API            | 컴포넌트 사이의 경계                     |
| 핵심 | Resource       | DB, 버킷 등 인프라                    |
| 조직 | User, Group    | 사람, 팀                           |
| 묶음 | System, Domain | 함께 기능하는 컴포넌트 묶음, System을 묶는 비즈니스 영역 |

### 관계

ownedBy, partOf, providesApi, consumesApi, dependsOn 등. 사용자가 직접 기술하지 않고 프로세서가 추론해 붙인다.

### 엔티티 필드

- 공통(metadata): name(필수, 1~63자, `[a-zA-Z0-9]`와 `-_.`), title, description, tags, labels, annotations, links(url, title, icon, type)
- Component(spec): type, lifecycle, owner(필수), system, dependsOn 등

### 등록 방식

정보의 원본은 저장소 안의 YAML 파일(`catalog-info.yaml`, 권장 이름)이며 DB는 그 사본이다.

- UI에서 YAML 파일의 URL 등록
- 템플릿으로 생성 시 자동 등록
- 설정 파일(app-config)의 `catalog.locations`에 위치 기술

### 처리 흐름

1. Ingestion: entity provider가 외부 소스에서 원시 엔티티를 가져와 DB에 저장
2. Processing: processor가 검증, 변환, 관계 계산
3. Stitching: 최종 엔티티로 합쳐 API로 제공

원본에서 더 이상 참조되지 않는 엔티티는 orphan으로 표시되며, 기본 설정에서는 자동 삭제된다.

## 3. TechDocs

- 저장소의 Markdown을 MkDocs로 정적 사이트로 빌드해 Backstage에서 표시한다.
- 빌드 결과 저장소: 로컬 파일시스템, S3, GCS, Azure Blob 등.
- 빌드·게시 흐름의 세부 [미확인].

## 4. 아키텍처

| 구성 요소          | 책임                                                       |
| -------------- | -------------------------------------------------------- |
| Frontend (App) | 화면 구성, 프론트엔드 플러그인, 플러그인 간 라우팅                            |
| Backend        | 플러그인별 API와 로직, 로깅·DB 접근·설정 등 공통 서비스. 여러 인스턴스로 분리 배포 가능 |
| Database       | 백엔드 데이터 저장. 플러그인마다 논리 DB 분리. 운영은 PostgreSQL 권장, SQLite는 테스트용 |
| Cache          | memory, Redis 등 선택                                       |

- 브라우저에서 외부 SaaS로 가는 요청은 Backstage 프록시를 거친다 (CORS 때문).
- 백엔드 플러그인끼리는 직접 호출하지 않고 네트워크로만 통신한다.
- 프론트엔드 → 백엔드 기본 호출 경로의 세부 [미확인].

## 출처

- https://backstage.io/docs/overview/what-is-backstage
- https://backstage.io/docs/overview/architecture-overview
- https://backstage.io/docs/features/software-catalog/
- https://backstage.io/docs/features/software-catalog/system-model
- https://backstage.io/docs/features/software-catalog/descriptor-format
- https://backstage.io/docs/features/software-catalog/life-of-an-entity
- https://backstage.io/docs/features/software-templates/
- https://backstage.io/docs/features/techdocs/
- https://backstage.io/docs/features/search/
- https://backstage.io/docs/features/kubernetes/
