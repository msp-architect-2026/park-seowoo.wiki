# 🔴 DDoS Attack & Defense

> K8s 기반 보안 API 게이트웨이의 DDoS 내성 검증을 위한 공격 시뮬레이션 및 방어 전략 문서

---

## 🖥️ 공격 환경 구성

### 공격 전용 노드 (Attacker VM)

| 항목 | 내용 |
|------|------|
| VM 이름 | Attacker_vm |
| IP | 192.168.10.104 |
| OS | Ubuntu 22.04 |
| 역할 | 클러스터와 분리된 DoS 시뮬레이션 전용 노드 |

### 설치 툴체인

| 툴 | 버전 | 용도 |
|----|------|------|
| hping3 | 3.0.0-alpha-2 | L4 SYN Flood |
| ab (ApacheBench) | 2.3 | L7 HTTP Flood |
| wrk | debian/4.1.0-3build1 | L7 HTTP Flood |

---

## 🧪 DoS 시뮬레이션

### 공격 대상
- 타겟: `192.168.10.242` (K8s Ingress)
- 방식: SYN Flood (`--rand-source`로 출발지 IP 위조)

### 공격 명령어
```bash
# L4 SYN Flood
sudo hping3 -S --flood --rand-source -p 80 192.168.10.242

# L7 HTTP Flood
ab -n 5000 -c 200 http://192.168.10.242/
wrk -t12 -c400 -d30s http://192.168.10.242/
```

### 공격 결과 타임라인

| 시간 | 현상 |
|------|------|
| 06:59 | SYN Flood 시작, kube-apiserver i/o timeout 발생 |
| 07:00 | Calico CNI 네트워크 스택 과부하, no route to host |
| 07:00~07:19 | Ingress Controller Leader Election 실패, 서비스 완전 다운 |
| 07:17 | TLS handshake timeout 발생 (CPU/네트워크 한계 도달) |
| 07:19~ | 공격 종료 후 자동 복구 시작 |

### 장애 시퀀스
```
SYN Flood 패킷 대량 유입
       ↓
Calico CNI 네트워크 스택 과부하
       ↓
kube-apiserver(10.96.0.1:443) 연결 불능
       ↓
Ingress Controller → apiserver 연결 단절
       ↓
Leader Election 실패 → 라우팅 기능 상실
       ↓
서비스 완전 다운 (Connection refused 111)
```

---

## 📊 Grafana 모니터링 결과

**대시보드:** Kubernetes / API server

| 지표 | 관측 결과 |
|------|----------|
| Availability (30d) | 99.945% (정상 100% 미달) |
| ErrorBudget | 06:50~07:00 구간 수집 중단 |
| Read SLI Requests | 07:00 구간 요청 0으로 급감 후 복구 |
| Write Availability | 99.926% |

> 공격 구간 Prometheus 메트릭 수집 자체가 중단됨
> → apiserver 마비로 인한 Observability Pipeline 영향 실증

---

## 🔍 핵심 발견사항

Nginx Ingress Rate Limiting은 **L7 HTTP 과다 요청** 방어에 효과적이나,
**L4 SYN Flood** 공격에 대해서는 Ingress 자체가 응답 불능 상태에 빠질 수 있음.

Rate Limiting 동작 이전에 **Calico CNI 및 kube-apiserver가 먼저 마비**되어
Ingress Controller의 리더 선출 및 라우팅 기능 전체가 상실되는 시나리오 실증됨.

---

## 🛡️ 도출된 개선 방향

### 1. OS 레벨 SYN 패킷 제한 (iptables)
```bash
iptables -A INPUT -p tcp --syn -m limit --limit 10/s --limit-burst 20 -j ACCEPT
iptables -A INPUT -p tcp --syn -j DROP
```

### 2. Calico GlobalNetworkPolicy 추가
- 비인가 소스 IP 대역 ingress 트래픽 전면 거부 정책 적용

### 3. kube-apiserver 네트워크 분리
- 컨트롤 플레인 트래픽과 데이터 플레인 트래픽 NIC 분리 검토

### 4. Prometheus Alertmanager 임계치 튜닝
- SYN_RECV 급증 감지 시 즉시 Telegram 알림 발송 설정