# ⚙️ Operations (운영 가이드)

> 클러스터 상태 확인, 서비스 접근, 장애 대응 등
> 실제 운영에 필요한 절차와 명령어를 기록한다.

---

## 1. 클러스터 구성

### 노드 현황
```bash
kubectl get nodes -o wide
```

<img width="949" height="148" alt="{B4FC5D8B-B63B-458A-8130-7BEB23EFC7F6}" src="https://github.com/user-attachments/assets/eeb3a2a9-8888-49d0-89dd-996bacc1a792" />


| 노드명 | 역할 | IP | OS | 컨테이너 런타임 |
|--------|------|----|----|----------------|
| vm-master | control-plane | 192.168.10.242 | Ubuntu 22.04.5 LTS | containerd 1.7.28 |
| vm-worker | worker | 192.168.10.224 | Ubuntu 22.04.5 LTS | containerd 1.7.28 |

Control Plane은 `vm-master`에서 단독으로 운영되며
실제 워크로드는 `vm-worker`에 스케줄링된다.
두 노드 모두 Kubernetes v1.29.15, containerd 기반으로 구성되어 있다.

---

## 2. 파드 운영 현황

### 전체 파드 상태 확인
```bash
kubectl get pods -A
```

<img width="937" height="675" alt="{00C381E2-0396-4CFC-BA66-EC1A5408CBA0}" src="https://github.com/user-attachments/assets/b5aefeba-f398-4c10-ae12-c2da7189a8ba" />

### 네임스페이스별 구성

| 네임스페이스 | 주요 파드 | 역할 |
|-------------|-----------|------|
| default | secure-api (x2), auth-service, mariadb | 핵심 애플리케이션 |
| monitoring | grafana, prometheus, alertmanager, loki | 모니터링 스택 |
| argocd | argocd-application-controller 외 | GitOps 배포 |
| calico-system | calico-node, calico-kube-controllers | CNI 네트워크 |
| ingress-nginx | ingress-nginx-controller | 트래픽 진입점 |

`secure-api`는 `replicas: 2`로 운영되어
파드 장애 시에도 서비스가 중단되지 않는다.

---

## 3. 서비스 및 접근 구성

### Ingress 현황
```bash
kubectl get ingress
```

<img width="628" height="95" alt="{B1820D8D-0F89-41A1-8D08-753DB731FE84}" src="https://github.com/user-attachments/assets/2af5ba78-c7ae-43f2-b8be-eddf503c1fe8" />


| Ingress명 | 호스트 | 주소 | 용도 |
|-----------|--------|------|------|
| api-ingress | api.example.com | 192.168.10.224 | API 게이트웨이 |
| auth-ingress | ai.seowoo.local | 192.168.10.224 | 인증 서비스 |
| secure-api-ingress | ai.seowoo.local | 192.168.10.224 | 보안 API |

모든 외부 트래픽은 Nginx Ingress Controller를 통해
`192.168.10.224` (vm-worker) 단일 진입점으로 수신된다.

### 주요 서비스 접근 정보

| 서비스 | 타입 | 포트 | 접근 방법 |
|--------|------|------|-----------|
| secure-api | ClusterIP | 80 | Ingress 경유 |
| auth-service | ClusterIP | 80 | Ingress 경유 |
| mariadb-service | ClusterIP | 3306 | 내부 전용 (Network Policy) |
| argocd-server | NodePort | 32254 | http://192.168.10.242:32254 |
| prometheus-stack-grafana | NodePort | 31767 | http://192.168.10.224:31767 |

`mariadb-service`는 ClusterIP + Calico Network Policy로
외부 및 비인가 파드의 접근이 이중으로 차단된다.

---

## 4. ArgoCD GitOps 배포

### 애플리케이션 상태 확인
```bash
kubectl get applications -n argocd
```

<img width="610" height="56" alt="{9F872B4B-AA3D-48A9-BB5B-05B08EFCAFC3}" src="https://github.com/user-attachments/assets/899ab2bb-8a0f-4664-8776-c9645f37fbfd" />


| 앱 이름 | Sync 상태 | Health 상태 |
|---------|-----------|-------------|
| secure-api | Unknown | Healthy |

`Health: Healthy`로 파드는 정상 운영 중이다.
`Sync: Unknown`은 GitLab 저장소와의 연결 상태로,
파드 운영 자체에는 영향을 주지 않는다.

### 수동 동기화 방법
```bash
# ArgoCD UI에서 수동 동기화
http://192.168.10.242:32254

# kubectl로 강제 동기화
kubectl patch application secure-api -n argocd \
  --type merge \
  -p '{"operation": {"sync": {"syncStrategy": {"force": {}}}}}'
```

---

## 5. 모니터링 접근

### Grafana 대시보드
```bash
# Grafana 접근 주소
http://192.168.10.224:31767
```

| 도구 | 접근 주소 | 용도 |
|------|-----------|------|
| Grafana | http://192.168.10.224:31767 | 실시간 메트릭 시각화 |
| Prometheus | ClusterIP 내부 접근 | 메트릭 수집 및 쿼리 |
| Alertmanager | ClusterIP 내부 접근 | 임계치 알림 관리 |
| Loki | ClusterIP 내부 접근 | 로그 수집 및 조회 |

---

## 6. 주요 운영 명령어

### 클러스터 상태 점검
```bash
# 노드 상태 확인
kubectl get nodes -o wide

# 전체 파드 상태 확인
kubectl get pods -A

# 비정상 파드 필터링
kubectl get pods -A | grep -v Running | grep -v Completed
```

비정상 파드 확인 시 `Running`과 `Completed` 상태를 제외하면
문제가 있는 파드만 빠르게 식별할 수 있다.

### 애플리케이션 파드 관리
```bash
# secure-api 파드 상태 확인
kubectl get pods -l app=secure-api

# 파드 로그 확인
kubectl logs -l app=secure-api --tail=50

# 파드 재시작
kubectl rollout restart deployment/secure-api
```

`rollout restart`는 서비스 중단 없이 파드를 순차적으로
재시작하는 안전한 방법이다.

### DB 상태 확인
```bash
# mariadb 파드 접속
kubectl exec -it $(kubectl get pods | grep mariadb | head -1 | awk '{print $1}') \
  -- mysql -uroot -pseowoo1234 chatdb

# 최근 로그 확인
kubectl exec -it $(kubectl get pods | grep mariadb | head -1 | awk '{print $1}') \
  -- mysql -uroot -pseowoo1234 chatdb \
  -e "SELECT id, created_at FROM chat_logs ORDER BY id DESC LIMIT 5;"
```

---

## 7. 장애 대응 시나리오

| 상황 | 원인 | 대응 방법 |
|------|------|-----------|
| 파드 CrashLoopBackOff | 컨테이너 오류 | `kubectl logs <pod>` 로그 확인 후 재시작 |
| 노드 NotReady | kubelet 중단 | 해당 노드에서 `sudo systemctl restart kubelet` |
| 429 Too Many Requests | Rate Limit 초과 | Ingress Rate Limit 설정 확인 |
| 401 Unauthorized | JWT 토큰 만료 | 토큰 재발급 |
| ArgoCD Sync Unknown | GitLab 연결 오류 | ArgoCD UI에서 Refresh 후 수동 Sync |
| DB 접근 불가 | Network Policy 또는 파드 오류 | `kubectl get pods | grep mariadb` 상태 확인 |

---

## 8. 알려진 이슈

| 이슈 | 원인 | 상태 |
|------|------|------|
| node-exporter 2개 Pending | prometheus-stack, prometheus-kube 중복 설치로 9100 포트 충돌 | 인지됨 — 모니터링 기능 자체는 정상 |
| ArgoCD Sync Unknown | GitLab webhook 미설정 | 인지됨 — 수동 Sync로 운영 중 |

---

## 9. 관련 파일

- `k8s/deployment.yaml`
- `k8s/secure-api-ingress.yaml`
- `network-policy.yaml`
- `alert-rules.yaml`



---
[◀ Previous](Technical-Docs) | [Archive](Home) | [Next ▶](API-Specification)