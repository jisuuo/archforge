# ADR-012: VM 2 OS와 자원 할당

- 상태: Accepted
- 날짜: 2026-12-02

## 배경

ADR-011의 첫 작업인 VM 2 생성을 위해 OS와 자원 할당을 정해야 했다. OS를 고르면 방화벽 도구도 함께 정해지며, ADR-010에서 짚은 "Docker의 방화벽 우회" 문제는 방화벽 도구에 따라 양상이 다르다.

Host 자원: Apple M1 Pro(8코어: 성능 6 + 효율 2), 메모리 16GB, 디스크 여유 약 16GB(2026-12-02 확인). 같은 날 Host 정리(사용하지 않는 Docker 이미지·볼륨·빌드 캐시, 시뮬레이터, 개발 도구 캐시 삭제) 후 약 86GB.

## 검토한 대안

| 대안 | 방화벽 도구 | 결과 |
| -- | -- | -- |
| **Ubuntu Server LTS (ARM64)** | ufw, iptables, nftables | **채택** |
| Debian | nftables 또는 ufw | 채택 안 함 |
| Rocky Linux | firewalld | 채택 안 함. 이후 확장 대상으로 남김 |

## 결정

- OS: Ubuntu Server LTS (ARM64). 버전은 구현 시점에 Docker가 공식 지원하는 최신 LTS를 확인하여 이 ADR에 추가한다.
- 방화벽: ufw와 그 하부의 iptables/nftables를 모두 다룬다.

| 항목   | 할당 |
| ---- | -- |
| vCPU | 2  |
| 메모리  | 4GB |
| 디스크  | 20GB (sparse) |

## 근거

- ufw뿐 아니라 하부의 iptables/nftables까지 직접 다룰 수 있어, Docker 규칙이 방화벽을 우회하는 동작을 관찰하기 좋다.
- 자료와 Docker 공식 지원이 가장 많아 마감 위험이 낮다.
- 이후 Rocky Linux(firewalld)로 확장해 방화벽 도구별 차이를 비교할 수 있다. 확장 시 새 ADR로 기록한다.
- vCPU 2, 메모리 4GB는 Web, WAS(JVM 약 1GB), DB, OS에 충분하고, VM 1을 2GB로 추가해도 Host에 약 10GB가 남는다.

## 트레이드오프

- sparse 디스크는 실제 사용량만큼 커지므로, VM 2의 이미지와 빌드 캐시가 늘어날 때 Host 디스크 사용량을 확인해야 한다.
- Host와 VM이 CPU, 메모리를 공유한다(ADR-009).

## 검증

- 실제 검증 결과: 아직 없음.

## 관련

- [ADR-009](ADR-009-vm-topology.md), [ADR-010](ADR-010-vm2-zones.md), [ADR-011](ADR-011-week1-scope.md)
