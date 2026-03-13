#  DDoS Attack & Defense

---

## 1. 테스트 계획

### 테스트 시나리오
내부 VM을 활용한 L4 SYN Flood 공격을 시뮬레이션하여
NGINX Ingress Rate Limiting이 네트워크 레벨 공격에
어느 수준까지 방어할 수 있는지 검증한다.
```
공격 VM (192.168.171.x 대역)
      │  SYN Flood
      ▼
타겟 (192.168.10.242)
      │
      ▼
Calico CNI → kube-apiserver → Ingress Controller
```

### 테스트 환경

| 항목 | 내용 |
|------|------|
| 공격 도구 | hping3 |
| 공격 방식 | L4 SYN Flood (랜덤 소스 IP) |
| 공격 대상 | 192.168.10.242 (Master Node) |
| 모니터링 | iftop, Grafana, kubectl logs |

### 기대 결과
- Rate Limiting이 L4 공격에도 동작하는지 확인
- 공격이 K8s 컨트롤 플레인까지 영향을 미치는지 확인

---

## 2. 테스트 진행

### 공격 명령어 실행
```bash
sudo hping3 -S --flood --rand-source -p 80 192.168.10.242
```

### 공격 트래픽 관측 (iftop)

공격 시작 직후 iftop으로 트래픽을 관측했다.

- 공격 초기 TX 피크: 61.4Kb
- RX 누적: 9.81MB
- 다수의 내부 IP에서 마스터노드로 SYN 패킷이 집중됐다
- 공격 VM에서 100% packet loss 발생 → 타겟 응답 불능 상태 진입

**[hping3 100% packet loss 화면]**

<img width="646" height="149" alt="Image" src="https://github.com/user-attachments/assets/8adcf66e-a351-4c56-ba7a-fe1da4a4c621" />

공격 VM에서 패킷을 보냈지만 응답이 전혀 오지 않는 상태로
타겟 노드가 응답 불능 상태에 빠진 것을 확인했다.

---

## 3. 결과 및 분석

### 장애 발생 시퀀스

공격 지속 시간은 06:59 ~ 07:19로 약 20분간 지속됐다.
장애는 아래 순서로 진행됐다.
```
SYN Flood 시작
      ↓
Calico CNI 네트워크 스택 과부하
      ↓
kube-apiserver 연결 불능
(i/o timeout / no route to host)
      ↓
Ingress Controller kube-apiserver 연결 단절
(EndpointSlice watch 실패, reflector 전부 timeout)
      ↓
TLS handshake timeout 발생
      ↓
Ingress Leader Election 실패
(트래픽 라우팅 기능 상실)
      ↓
서비스 완전 다운
(Connection refused 111)
```

**[kube-apiserver 연결 불능 로그]**

<img width="948" height="76" alt="Image" src="https://github.com/user-attachments/assets/581fcdcb-7190-4d8c-a74e-e0b8fb00a823" />

kube-apiserver로의 연결이 i/o timeout과
no route to host 오류로 완전히 끊긴 것을 확인했다.
이로 인해 Ingress Controller가 라우팅 설정을
갱신하지 못하는 상태가 됐다.

**[Connection refused 화면]**

<img width="590" height="196" alt="Image" src="https://github.com/user-attachments/assets/94a92ceb-5bf9-431b-9395-a592847ec78a" />

외부에서 HTTP 요청을 보내면 Connection refused 111
오류가 발생하며 서비스가 완전히 다운된 상태를 확인했다.

**[Grafana 공격 구간 트래픽 스파이크]**

<img width="904" height="791" alt="Image" src="https://github.com/user-attachments/assets/4457c2b3-9136-4bef-8f35-7fe2a00f25b6" />

Grafana 대시보드에서 공격 구간(06:50~07:00)에
트래픽 스파이크와 ErrorBudget 수집 중단이 확인됐다.
Availability는 99.945%로 측정됐다.

### 검증 결과 요약

| 항목 | 결과 | 비고 |
|------|------|------|
| SYN Flood 트래픽 도달 | ✅ 확인 | iftop RX 누적 9.81MB |
| 100% Packet Loss | ✅ 확인 | 타겟 응답 불능 진입 |
| kube-apiserver 연결 불능 | ✅ 확인 | i/o timeout / no route to host |
| TLS handshake timeout | ✅ 확인 | 네트워크/CPU 과부하 |
| Ingress Leader Election 실패 | ✅ 확인 | 약 20분간 지속 |
| 서비스 완전 다운 | ✅ 확인 | Connection refused (111) |
| Nginx Rate Limiting 429 응답 | ❌ 미확인 | Ingress 자체 기능 상실 |

### 핵심 발견사항
NGINX Ingress Rate Limiting은 L7 HTTP 레벨의
과도한 요청을 제어하는 데 효과적이지만
L4 SYN Flood 공격에 대해서는 Ingress 자체가
응답 불능 상태에 빠질 수 있다.

Rate Limiting이 동작하기 이전에 Calico CNI와
kube-apiserver가 먼저 마비되어 Ingress Controller의
리더 선출 및 라우팅 기능 전체가 상실되는 것을 확인했다.

**[복구 후 노드 정상 상태]**

<img width="647" height="469" alt="Image" src="https://github.com/user-attachments/assets/f48a717c-8b01-4aae-bc1d-f9751c3dcb59" />

공격 종료 후 노드가 정상 상태로 복구된 것을 확인했다.

---

## 4. 개선 계획

### 현재 설정의 한계
Rate Limiting은 L7 레벨에서만 동작하기 때문에
L4 SYN Flood 공격이 들어오면 Ingress까지
트래픽이 도달하기 전에 이미 시스템이 마비된다.

### 개선 방향

| 항목 | 내용 | 기대 효과 |
|------|------|---------|
| iptables SYN 제한 | SYN 패킷을 OS 레벨에서 10/s로 제한 | L4 공격 조기 차단 |
| Calico GlobalNetworkPolicy | 비인가 소스 IP 대역 전면 거부 | 분산 공격 사전 차단 |
| 컨트롤 플레인 NIC 분리 | kube-apiserver 전용 네트워크 분리 | 컨트롤 플레인 보호 |
| Alertmanager 튜닝 | SYN_RECV 급증 시 Telegram 즉시 알림 | 공격 조기 감지 |

### iptables 적용 예시
```bash
iptables -A INPUT -p tcp --syn -m limit \
  --limit 10/s --limit-burst 20 -j ACCEPT
iptables -A INPUT -p tcp --syn -j DROP
```

### 개선 후 기대 효과
OS 레벨에서 SYN 패킷을 제한하면
Calico CNI까지 과부하가 전달되기 전에
공격 트래픽을 차단할 수 있다.
Calico GlobalNetworkPolicy와 함께 적용하면
분산 공격에도 대응 가능한 다층 방어 구조를
구성할 수 있다.

---

## 5. 회고

이번 테스트에서 가장 놀라웠던 점은
NGINX Rate Limiting이 전혀 동작하지 않았다는 것이다.
Rate Limiting이 문제가 아니라
그보다 훨씬 아래 레이어인 Calico CNI와
kube-apiserver가 먼저 마비됐기 때문이었다.

L7 레벨 보안만으로는 L4 공격을 막을 수 없다는 것을
직접 경험했고 계층별 방어 전략이 필요하다는 것을 느꼈다.

향후에는 iptables와 Calico GlobalNetworkPolicy를
함께 적용하여 L4 레벨부터 방어하는 구조를
구성할 예정이다.


---
[◀ Previous](Data-&-Security) | [Archive](Home) | [Next ▶](JWT-Auth-Bypass-Test)