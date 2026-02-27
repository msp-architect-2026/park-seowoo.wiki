### 1. 하드웨어 및 가상화 자원 할당 (Hardware Resources)

본 프로젝트는 안정적인 멀티 노드 구동을 위해 충분한 하드웨어 자원을 할당하여 구축되었습니다.

| 구분 | 세부 항목 | 사양 / 설정값 | 비고 |
| :--- | :--- | :--- | :--- |
| **Host PC** | CPU | AMD Ryzen 5 7600 (6C/12T) | 고성능 멀티 프로세싱 지원 |
| | RAM | 32GB DDR5 | 다중 VM 구동 핵심 자원 |
| | GPU | NVIDIA RTX 4060 Ti | 향후 AI 추론 가속 고려 |
| **Virtualization** | Hypervisor | Oracle VM VirtualBox 7.x | 오픈소스 기반 가상화 솔루션 |
| **Master Node** | OS | Ubuntu 22.04.3 LTS | K8s 컨트롤 플레인 전용 |
| **(vm-master)** | Spec | 2 vCPU / 4GB RAM / 100GB Disk | 관리 컴포넌트 안정화 사양 |
| **Worker Node** | OS | Ubuntu 22.04.3 LTS | 애플리케이션 파드 전용 |
| **(vm-worker)** | Spec | 2 vCPU / 4GB RAM / 100GB Disk | AI 모델 및 DB 부하 분산 사양 |

**[ 설계 의사결정 이유 ]**
* **100GB RAM 채택**: 실습 환경의 안정적인 멀티 노드 구동을 위해 고용량 RAM을 배정하였습니다.
* **Ingress 도입**: 실제 서비스 환경과 유사한 도메인 기반 접근 제어를 위해 Ingress Controller를 사용하였습니다.

---

### 2. 인프라 트러블슈팅 기록 (Infrastructure Troubleshooting)

* **문제 상황**: 인프라 구축 중 `No route to host` 문제 발생.
* **원인 분석**: 가상 네트워크 인터페이스 설정 및 DNS 해석 불가 확인.
* **해결 과정**: `/etc/hosts` 설정 및 ClusterIP/Pod IP 직접 검증을 통해 가상 네트워크 인터페이스 설정의 중요성을 체감함.