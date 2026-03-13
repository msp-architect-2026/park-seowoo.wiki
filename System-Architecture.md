#  Infrastructure 상세 설계

---

## 1. 하드웨어 및 가상화 자원 할당 (Hardware Resources)

| 구분 | 세부 항목 | 사양 / 설정값 | 비고 |
| :--- | :--- | :--- | :--- |
| **Host PC** | CPU | AMD Ryzen 5 7600 (6C/12T) | 멀티 프로세싱 지원 |
| | RAM | 32GB DDR5 | 다중 VM 구동 핵심 자원 |
| | GPU | NVIDIA RTX 4060 Ti | AI 추론 가속 고려 |
| **Virtualization** | Hypervisor | Oracle VM VirtualBox 7.x | 가상화 솔루션 |
| **Master Node** | OS | Ubuntu 22.04.3 LTS | K8s 컨트롤 플레인 |
| **(vm-master)** | IP | 192.168.10.242 | 내부 고정 IP |
| | Spec | 2 vCPU / 4GB RAM / 100GB Disk | 관리 컴포넌트 전용 |
| **Worker Node** | OS | Ubuntu 22.04.3 LTS | 애플리케이션 파드 전용 |
| **(vm-worker)** | IP | 192.168.10.224 | 내부 고정 IP |
| | Spec | 2 vCPU / 4GB RAM / 100GB Disk | 서비스 파드 실행 |

**[ 설계 의사결정 이유 ]**
- **VM 스펙 4GB RAM 제한**: Host PC 자원을 과도하게 할당하면
  VM이 불안정해지는 문제가 있어 각 노드에 4GB로 제한했다.
- **Ingress Controller 도입**: 단순 NodePort 방식보다
  도메인 기반 라우팅과 Rate Limiting을 인프라 레벨에서
  처리할 수 있어 Ingress Controller를 선택했다.
- **Calico CNI 선택**: 기본 CNI보다 Network Policy 기능이
  풍부하여 Pod 간 통신 제어에 적합했다.

---

## 2. Kubernetes 클러스터 구성

| 항목 | 내용 |
|------|------|
| **K8s 버전** | v1.29.15 |
| **CNI** | Calico |
| **Container Runtime** | containerd 1.7.28 |
| **Ingress Controller** | NGINX Ingress Controller |
| **서비스 타입** | NodePort (32564/TCP) |

### 주요 컴포넌트

| 네임스페이스 | 컴포넌트 | 역할 |
|------------|---------|------|
| kube-system | coredns, etcd, kube-apiserver | 클러스터 핵심 컴포넌트 |
| ingress-nginx | ingress-nginx-controller | 트래픽 라우팅 및 Rate Limiting |
| calico-system | calico-node, calico-kube-controllers | 네트워크 정책 제어 |
| default | secure-api, auth-service, mariadb | 애플리케이션 서비스 |
| monitoring | prometheus, grafana, alertmanager | 모니터링 |

---

## 3. 네트워크 구성

### 트래픽 흐름
```
클라이언트 (브라우저)
      │  HTTP :32564
      ▼
NGINX Ingress Controller (NodePort)
      │  Rate Limiting 검사
      │  JWT 인증 검사 (auth-service 연동)
      ├──────────────────────────────┐
      │ /login, /validate            │ /, /ask
      ▼                              ▼
auth-service:80                secure-api:80
(Flask JWT 인증)               (FastAPI AI 서비스)
      │                              │
      ▼                              ▼
mariadb-service:3306           Groq Cloud API
(사용자 인증 DB)               (AI 추론)
```

### 서비스 포트 구성

| 서비스 | ClusterIP | 포트 | 역할 |
|--------|----------|------|------|
| ingress-nginx-controller | 10.110.228.199 | 32564/TCP | 외부 트래픽 진입점 |
| secure-api | 10.97.236.215 | 80/TCP | AI 서비스 |
| auth-service | 10.96.208.45 | 80/TCP | JWT 인증 서비스 |
| mariadb-service | 10.97.172.227 | 3306/TCP | 데이터베이스 |

---

## 4. 보안 구성

### Kubernetes Secret 관리

| Secret 이름 | 포함 데이터 | 용도 |
|------------|-----------|------|
| api-secrets | GROQ_API_KEY, ENCRYPTION_KEY | AI API 키 및 암호화 키 |
| jwt-secret | JWT_SECRET_KEY | JWT 서명 키 |
| ai-api-secret | API_KEY | AI 서비스 인증 |

### Ingress 보안 설정

| 항목 | 설정값 | 역할 |
|------|--------|------|
| limit-rps | 10 | 초당 요청 제한 |
| limit-burst-multiplier | 2 | 버스트 허용 배수 |
| limit-connections | 20 | 동시 연결 제한 |
| auth-url | auth-service/validate | JWT 검증 연동 |
| configuration-snippet | X-Auth-User 등 헤더 제거 | 헤더 주입 공격 방어 |


---
[◀ Previous](Home) | [Archive](Home) | [Next ▶](Application-Design)