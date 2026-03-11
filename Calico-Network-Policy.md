# 🌐 Calico Network Policy

> Calico CNI의 Network Policy를 적용하여
> MariaDB 파드에 대한 접근을 허용된 서비스로만 제한하고
> 외부 및 불특정 파드의 직접 접근을 차단한 구성을 기록한다.

---

## 1. 개요

Kubernetes 기본 네트워크 설정에서는 같은 클러스터 내 모든 파드가
서로 자유롭게 통신할 수 있다.

즉, Network Policy가 없다면 클러스터 내 어떤 파드라도
MariaDB에 직접 접속하여 데이터를 조회하거나 삭제할 수 있다.

Network Policy는 **화이트리스트 방식**으로 동작한다.
Policy가 적용된 파드는 명시적으로 허용된 트래픽 외에는
모두 차단되기 때문에 허용 규칙에 없는 파드는 접근 자체가 불가능하다.

본 프로젝트에서는 MariaDB 파드에 Network Policy를 적용하여
`auth-service`와 `secure-api`만 3306 포트로 접근할 수 있도록 제한했다.

---

## 2. 동작 원리

### Network Policy 적용 전/후 비교

| 구분 | Network Policy 없음 | Network Policy 적용 |
|------|-------------------|-------------------|
| 임의 파드 → MariaDB | ✅ 접근 가능 | ❌ 차단 |
| auth-service → MariaDB | ✅ 접근 가능 | ✅ 접근 가능 |
| secure-api → MariaDB | ✅ 접근 가능 | ✅ 접근 가능 |
| 외부 직접 접근 | ❌ ClusterIP로 차단 | ❌ ClusterIP + Policy로 차단 |

### 화이트리스트 방식

Network Policy는 허용 규칙만 정의한다.
Policy가 적용된 순간 명시되지 않은 모든 트래픽은 자동으로 차단된다.

```
Policy 적용 전: 모든 파드 → MariaDB 접근 가능
Policy 적용 후: auth-service, secure-api → 접근 가능
               그 외 모든 파드            → Connection timed out
```

### podSelector 동작 방식

Network Policy는 Kubernetes 라벨을 기반으로 파드를 선택한다.
`matchLabels: app: mariadb` 로 지정하면
`app=mariadb` 라벨이 붙은 파드에만 Policy가 적용된다.

```
podSelector (대상 파드 선택)
    matchLabels: app: mariadb  → MariaDB 파드에 Policy 적용

ingress.from.podSelector (허용할 파드 선택)
    matchLabels: app: auth-service  → auth-service 파드만 접근 허용
    matchLabels: app: secure-api    → secure-api 파드만 접근 허용
```

### policyTypes 설명

| 타입 | 설명 |
|------|------|
| Ingress | 파드로 들어오는 트래픽 제어 |
| Egress | 파드에서 나가는 트래픽 제어 |

본 프로젝트에서는 MariaDB로 들어오는 트래픽만 제어하면 되므로
`policyTypes: Ingress` 만 설정했다.

### MariaDB 서비스 구조

MariaDB는 `ClusterIP` 타입의 서비스로 배포되어 있어
클러스터 외부에서는 직접 접근이 불가능하다.
Network Policy는 클러스터 내부의 파드 간 접근을 추가로 제어한다.

```
bash
kubectl get svc mariadb-service
# mariadb-service   ClusterIP   10.97.172.227   <none>   3306/TCP
```

### 트래픽 흐름

```
외부 공격자
    ↓ 직접 접근 시도
ClusterIP (외부 접근 불가) → 1차 차단

클러스터 내 임의 파드
    ↓ MariaDB 접근 시도
Calico Network Policy → 2차 차단 (Connection timed out)

auth-service / secure-api
    ↓ MariaDB 접근
Calico Network Policy → 허용 (3306 포트)

```


---

## 3. Calico 설치 확인

```
bash
kubectl get pods -A | grep calico
```

<img width="667" height="299" alt="{12AAA7C6-B310-4641-9288-5C4D2C2BD382}" src="https://github.com/user-attachments/assets/8b24c1c4-7274-4ec7-beeb-be0d6d60efae" />

- `calico-system` 네임스페이스에 정상 실행 중 확인
- `calico-apiserver`, `calico-node`, `calico-kube-controllers` 전부 Running 확인

---

## 4. Network Policy 설정

### 적용된 Policy 목록

```
bash
kubectl get networkpolicy -n default
```

<img width="623" height="100" alt="{8F665B2A-18C7-4495-B976-843A176FA8D4}" src="https://github.com/user-attachments/assets/112196fb-e98b-4d29-ba07-8fc2aaf23596" />

### Network Policy yaml

```
bash
cat ~/secure-api-project/*.yaml | grep -A50 "NetworkPolicy"
```

<img width="824" height="859" alt="{8CC2B44F-FC72-4163-B681-E2AC63C908E2}" src="https://github.com/user-attachments/assets/b57fdd1d-49f7-42c5-879f-28f023a15c57" />

### mariadb-network-policy

MariaDB 파드에 대한 접근을 `auth-service`와 `secure-api`만 허용한다.
그 외 모든 파드는 차단된다.

```
yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mariadb-network-policy
spec:
  podSelector:
    matchLabels:
      app: mariadb
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: auth-service
    - podSelector:
        matchLabels:
          app: secure-api
    ports:
    - protocol: TCP
      port: 3306
```

### auth-service-network-policy

`auth-service` 파드는 외부에서 5000 포트로만 접근을 허용한다.

```
yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: auth-service-network-policy
spec:
  podSelector:
    matchLabels:
      app: auth-service
  policyTypes:
  - Ingress
  ingress:
  - ports:
    - protocol: TCP
      port: 5000
```

### secure-api-network-policy

`secure-api` 파드는 외부에서 8000 포트로만 접근을 허용한다.

```
yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: secure-api-network-policy
spec:
  podSelector:
    matchLabels:
      app: secure-api
  policyTypes:
  - Ingress
  ingress:
  - ports:
    - protocol: TCP
      port: 8000
```

---

## 5. 테스트 결과

### 테스트 시나리오

| # | 시나리오 | 설명 |
|---|---------|------|
| 1 | 임의 파드에서 MariaDB 접근 | 허용되지 않은 파드 → 차단 확인 |
| 2 | secure-api 파드에서 MariaDB 접근 | 허용된 파드 → 접근 확인 |

### 테스트 실행

```
bash
# 임의 파드에서 MariaDB 접근 시도 (차단 확인)
kubectl run test-pod --image=busybox -it --rm --restart=Never -- \
  sh -c "nc -zv mariadb-service 3306; echo exit:$?"

# secure-api 파드에서 MariaDB 접근 시도 (허용 확인)
kubectl exec -it $(kubectl get pods | grep secure-api | head -1 | awk '{print $1}') \
  -- python3 -c "import socket; s=socket.socket(); s.settimeout(3); \
  s.connect(('mariadb-service',3306)); print('connected'); s.close()"
```

<img width="649" height="196" alt="{F8188CC1-6513-4D2D-B8A3-636C4EB80E86}" src="https://github.com/user-attachments/assets/014fdb5a-0b7a-4356-a674-fb3122c565cb" />

| # | 테스트 항목 | 결과 |
|---|----------|------|
| 1 | 임의 파드 → MariaDB 접근 | Connection timed out (차단) |
| 2 | secure-api → MariaDB 접근 | connected (허용) |

---

## 6. 관련 파일

- `k8s/mariadb-deployment.yaml`
- `k8s/secure-api-deployment.yaml`
















