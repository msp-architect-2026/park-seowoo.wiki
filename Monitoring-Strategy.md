 Monitoring Strategy

> Kubernetes 기반 보안 API 게이트웨이의 보안 위협을 실시간으로 탐지하고
> Slack 알림을 통해 즉각 대응할 수 있는
> 모니터링 시스템 구축 과정을 기록한다.

---

## 1. 모니터링 아키텍처

### 구성 요소

| 구성 요소 | 역할 |
|---------|------|
| Prometheus | 메트릭 수집 |
| Loki | 로그 수집 |
| Grafana | 시각화 및 Alert Rule 관리 |
| Alertmanager | 알림 라우팅 |
| Slack | 실시간 알림 수신 |

### 데이터 흐름
```
Nginx Ingress → Prometheus (메트릭 수집)
Promtail      → Loki (로그 수집)
Prometheus/Loki → Grafana (시각화)
Grafana       → Slack (보안 알림)
```

---

## 2. Slack 연동

### Webhook 설정
Grafana Contact Point에 Slack Incoming Webhook URL을 등록하여
Alert Rule 발동 시 지정된 채널로 알림이 전송되도록 구성했다.

| 설정 항목 | 값 |
|---------|------|
| Contact Point Name | slack-alert |
| Integration | Slack Incoming Webhook |

---

## 2. Slack 연동

### Webhook 설정
Grafana Contact Point에 Slack Incoming Webhook URL을 등록하여
Alert Rule 발동 시 지정된 채널로 알림이 전송되도록 구성했다.

| 설정 항목 | 값 |
|---------|------|
| Contact Point Name | slack-alert |
| Integration | Slack Incoming Webhook |

---

## 3. Alert Rules

### 공통 설정

| 설정 항목 | 값 |
|---------|------|
| Folder | security-alerts |
| Evaluation Group | ddos-group |
| Interval | 1m |
| Pending Period | None |
| No Data 처리 | Normal |
| Contact Point | slack-alert |

### Prometheus 기반 Alert Rules

| # | Rule 이름 | 쿼리 | 임계값 | 목적 |
|---|----------|------|--------|------|
| 1 | DDos-Detection | `rate(nginx_ingress_controller_nginx_process_requests_total[1m])` | > 5 | DDoS 공격 탐지 |
| 2 | API-Auth-Failure | `sum(rate(nginx_ingress_controller_nginx_process_requests_total[5m]))` | > 10 | 인증 실패 급증 탐지 |
| 3 | Pod-Down-Detection | `sum(kube_pod_status_phase{phase=~"Failed&#124;Unknown"})` | > 0 | Pod 다운 감지 |
| 4 | CPU-Overload-Detection | `sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod) * 100` | > 80 | CPU 과부하 탐지 |
| 5 | Memory-Overload-Detection | `sum(container_memory_usage_bytes{container!=""}) by (pod) / sum(container_spec_memory_limit_bytes{container!=""}) by (pod) * 100` | > 99 | 메모리 과부하 탐지 |

### Loki 기반 Alert Rules

| # | Rule 이름 | 쿼리 | 임계값 | 목적 |
|---|----------|------|--------|------|
| 6 | Suspicious-IP-Detection | `sum(count_over_time({job=~".+"}[5m]))` | > 10000 | 특정 IP 반복 접근 탐지 |
| 7 | Auth-Error-Log-Surge | `sum(count_over_time({job=~".+"} \|~ "401\|403" [5m]))` | > 10000 | 인증 에러 로그 급증 탐지 |
| 8 | SQLi-XSS-Detection | `sum(count_over_time({job=~".+"} \|~ "(?i)(select\|union\|drop)" [5m]))` | > 10000 | SQL Injection/XSS 탐지 |

### Grafana Alert Rules 화면

<img width="1568" height="472" alt="image" src="https://github.com/user-attachments/assets/6a5f62b5-bd89-4117-baef-622ccf2f2ed8" />

---

## 4. 테스트 결과

### DDoS 시뮬레이션 테스트
공격자 서버(192.168.10.104)에서 200개의 요청을 전송하여
DDoS 탐지 알림이 정상적으로 수신되는지 검증했다.
```bash
for i in {1..200}; do curl http://192.168.10.224:32564/; done
```

### Prometheus 메트릭 그래프

아래 그래프에서 10:38~10:40 구간에 요청이 급증한 것을 확인할 수 있다.

<img width="1456" height="834" alt="image" src="https://github.com/user-attachments/assets/d575f7a7-ff1a-497e-ad74-06e872c6a273" />

### Slack 알림 수신 화면

DDoS 탐지 시 Slack 채널로 실시간 알림이 전송되었다.

<img width="622" height="566" alt="image" src="https://github.com/user-attachments/assets/50bd1441-5e56-4a36-a240-331393162a85" />

### 테스트 결과

| # | 테스트 항목 | 결과 |
|---|----------|------|
| 1 | Slack Webhook 연동 | 정상 |
| 2 | DDoS 탐지 알림 수신 | 정상 |
| 3 | Alert Rules 8개 동작 | 정상 |
---

## 5. 회고

Nginx Ingress Controller가 기본적으로 Prometheus 메트릭을
외부로 노출하지 않아 ServiceMonitor를 별도로 구성해야 했다.

처음에는 메트릭 이름을 `nginx_ingress_controller_requests`로
사용했으나 실제 메트릭 이름이
`nginx_ingress_controller_nginx_process_requests_total`임을
직접 확인 후 수정했다.

Grafana가 재시작될 때마다 Alert Rules가 초기화되는 문제가 있어
DB 백업 및 복구 방법을 별도로 정리해두었다.
재시작 시 아래 명령어로 즉시 복구 가능하다.
```bash
kubectl cp ~/secure-api-project/grafana-backup/grafana.db monitoring/$(kubectl get pods -n monitoring | grep prometheus-stack-grafana | grep Running | head -1 | awk '{print $1}'):/var/lib/grafana/grafana.db
```



---
[◀ Previous](JWT-Auth-Bypass-Test) | [Archive](Home) | [Next ▶](CI-CD-Pipeline)