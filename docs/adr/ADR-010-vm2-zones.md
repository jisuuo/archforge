# ADR-010: VM 2 Zone 경계

- 상태: Accepted
- 날짜: 2026-12-02

## 배경

ADR-009에 따라 1주차에는 Host와 VM 2(Service Environment)를 구성한다. VM 2를 구축하려면 구성 요소를 어느 Zone에 둘지, Zone 사이에 어떤 연결만 허용할지 정해야 했다. 방화벽 규칙과 Docker 네트워크 설정은 이 정의를 그대로 옮긴 것이 된다.

[인프라 설계 방향](../infra-direction.md)에 따라 Management, DMZ, Application, Data Zone으로 나누고, VM 방화벽과 Docker 네트워크를 서로 다른 책임으로 구분한다.

| 수단 | 다루는 경계 |
| -- | -- |
| VM 방화벽 | VM 밖에서 안으로 들어오는 연결 (Host, 이후 VM 1) |
| Docker 네트워크 | 컨테이너 사이의 연결 |

## 검토한 대안

| 항목 | 대안 | 결과 |
| -- | -- | -- |
| Docker 네트워크 | 네트워크 하나에 Web, WAS, DB | 채택 안 함. Web에서 DB로 직접 접근이 가능함 |
| Docker 네트워크 | **`dmz-app`(Web, WAS) + `app-data`(WAS, DB)** | **채택** |
| Data Zone 외부 통신 | 허용 | 채택 안 함 |
| Data Zone 외부 통신 | **`app-data`를 `internal` 네트워크로 두어 금지** | **채택** |
| 개발 중 DB 접근 | VM 밖으로 DB 포트 공개 | 채택 안 함. Web만 외부 노출(ADR-006)과 충돌 |

## 결정

| Zone        | 구성 요소          | 들어오는 연결 허용       | 구현 수단 |
| ----------- | -------------- | ---------------- | ----- |
| Management  | VM 2의 OS (SSH) | Host → SSH(22)   | VM 방화벽 |
| DMZ         | Web            | Host → Web 포트    | VM 방화벽 + Docker 포트 공개 |
| Application | WAS            | Web → WAS        | Docker 네트워크 `dmz-app` |
| Data        | DB             | WAS → DB         | Docker 네트워크 `app-data` (`internal`) |

- 위에 없는 연결은 모두 차단한다(Default Deny).
- WAS만 `dmz-app`과 `app-data`에 동시에 연결된다. Web과 DB는 공유하는 네트워크가 없다.
- 컨테이너는 Docker 네트워크의 이름 해석으로 서로를 찾는다(예: `was`, `db`).
- `app-data`는 `internal` 네트워크로 두어 DB가 외부로 나가는 연결을 막는다. 이미지 내려받기는 Docker 엔진이 수행하므로 영향이 없다.
- SSH는 Host에서만 허용한다. VM 1의 접근 권한은 VM 1 도입 시 따로 논의한다.
- 개발 중 DB 접근은 `docker exec`로 DB 컨테이너 안에서 수행한다.
- Docker가 VM 방화벽 규칙을 우회할 수 있으므로, 설정 후 실제 접근 테스트로 검증한다. 테스트 방법은 구현 시 정한다.

## 근거

- Web에서 DB로 가는 네트워크 경로가 없으므로 3-Tier 경계가 네트워크 수준에서 강제된다. WAS 컨테이너는 패킷을 다른 네트워크로 넘기는 라우터가 아니므로, Web이 WAS를 거쳐 DB로 갈 수 없다.
- DB는 외부와 통신할 이유가 없으므로 경로를 열어 두지 않는다.
- 관리 경로(SSH)와 서비스 경로(Web)가 분리된다.

## 트레이드오프

- WAS가 Application Zone과 Data Zone을 잇는 유일한 다리다. WAS가 탈취되면 DB까지 닿을 수 있다.
- Docker 네트워크 분리는 VM이나 물리 서버 수준의 격리와 같지 않다(ADR-009).
- DB 확장 기능(예: pgvector)은 컨테이너 안에서 내려받을 수 없으므로 확장이 포함된 이미지를 사용해야 한다.
- 규칙을 두 곳(VM 방화벽, Docker 네트워크)에서 관리하므로 둘이 어긋나지 않는지 확인해야 한다.

## 검증

- 예상 효과
  - Host에서 Web 포트와 SSH에만 접속된다. WAS와 DB 포트에는 접속되지 않는다.
  - Web 컨테이너에서 DB로 연결되지 않는다.
  - DB 컨테이너에서 외부로 연결되지 않는다.
- 실제 검증 결과: 아직 없음.

## 관련

- [ADR-006](ADR-006-tier-responsibilities.md), [ADR-009](ADR-009-vm-topology.md), [인프라 설계 방향](../infra-direction.md)
