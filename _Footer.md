# 🛡️ K8s 기반 보안 API Gateway 및 AI IoT 서비스 구축

> **프로젝트 요약:** 클라우드 네이티브 환경에서 외부 공격(DDoS, SQL Injection 등)으로부터 인프라를 보호하고, 안정적인 AI IoT 서비스를 제공하기 위한 **Kubernetes 기반 보안 아키텍처** 설계 및 구현 프로젝트입니다.

---

## 1. 🎯 프로젝트 배경 및 목적
* **배경:** AI 서비스 확산에 따른 보안 위협 증가 및 클라우드 네이티브 보안 전략의 필수성 대두.
* **목적:** * Kubernetes Native 보안 도구(Network Policy, Ingress)를 활용한 계층적 방어 체계 구축.
    * Prometheus/Grafana를 통한 Full-Stack 관측성(Observability) 확보.
    * FastAPI와 OpenAI API를 연동한 실전형 AI 서비스 배포.

---

## 2. 🏗️ 시스템 아키텍처 (Architecture)
![Architecture Diagram](이미지_주소_또는_업로드_파일_링크)
*상세 설명: Ingress Layer에서의 Rate Limiting부터 Database Layer의 격리까지 단계별 보안 적용.*

---

## 3. 🛠️ 기술 스택 (Tech Stack)

| 분류 | 상세 기술 |
| :--- | :--- |
| **Infrastructure** | Ubuntu 22.04 LTS, **K8s (Standard Cluster)**, Calico CNI |
| **Container** | Docker (containerd), Nginx Ingress Controller |
| **Backend/AI** | Python (FastAPI), OpenAI API, PostgreSQL |
| **Security** | K8s Network Policy, JWT, SSL/TLS, AES-256 |
| **Observability** | Prometheus, Grafana, Alertmanager |

---

## 4. ✨ 핵심 기능 및 보안 액션 (Key Features)
### 🔒 Security & Traffic Control
* **Nginx Ingress Rate Limiting:** 특정 IP의 비정상적 요청(ab 툴 시뮬레이션) 발생 시 네트워크 레벨 자동 차단.
* **Zero Trust Network:** Calico CNI 기반의 **Network Policy**를 적용하여 DB Pod를 애플리케이션 계층 외로부터 완전 격리.
* **Data Encryption:** Application Level에서 AES-256 암호화를 통해 DB 내 민감 정보 보호.

### 📈 Observability & AI
* **Full-stack Monitoring:** Node, Pod, Service 레벨의 메트릭 수집 및 시각화.
* **Self-healing:** K8s 기본 기능을 통한 서비스 고가용성 보장 및 장애 자동 복구.
* **Alerting:** 임계치 초과 시 Slack/Telegram 실시간 알림 연동.

---

## 5. 📅 프로젝트 마일스톤 (Milestone)
1.  **1주차:** K8s 클러스터 하드닝 및 서비스 배포 (Cgroup, Calico, Ingress 설정)
2.  **2주차:** 관측성 구축 및 보안 시뮬레이션 (부하 테스트, 트러블슈팅 문서화)

---

## 💡 K3s 대비 Standard K8s 전환의 기술적 의의 (면접 포인트)
* **Runtime Control:** `containerd`의 직접 제어 및 `config.toml` 최적화 경험.
* **Advanced Networking:** Flannel 대신 **Calico**를 사용하여 엔터프라이즈급 보안 정책(Network Policy) 구현.
* **Component Analysis:** `etcd`, `api-server` 등 Control Plane 컴포넌트의 통신 구조 이해.