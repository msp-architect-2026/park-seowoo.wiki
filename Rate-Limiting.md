#  Rate Limiting

> NGINX Ingress Controller의 Rate Limiting 설정을 통해
> 과도한 API 요청을 차단하고
> DDoS 공격을 인프라 레벨에서 방어한다.

---

## 1. 개요

AI 서비스는 요청 하나당 높은 컴퓨팅 비용이 발생한다.
악의적인 사용자가 짧은 시간에 대량의 요청을 보내면
서버 자원이 고갈되어 정상 사용자까지 서비스를 이용할 수 없게 된다.

이를 방지하기 위해 Nginx Ingress Controller 레벨에서
Rate Limiting을 적용하여 초당 요청 수를 제한한다.

---

## 2. 동작 원리


```
클라이언트 요청
    ↓
Nginx Ingress Controller
    ↓ limit_req_zone으로 IP별 요청 수 추적
    ↓
10 RPS 이하         → 정상 처리 (HTTP 200)
10 RPS 초과 ~ 20개  → 버스트 대기 후 처리
20개 초과           → 즉시 차단 (HTTP 429)
```


---

---

## 4. 설정 확인

### Ingress Annotation 확인

> `kubectl describe ingress secure-api-ingress -n default`

![Ingress Annotation](https://github.com/user-attachments/assets/54fd7117-e02d-454c-b549-62c80ae3567a)

- `limit-rps: 10` 적용 확인
- `limit-burst-multiplier: 2` 적용 확인
- `auth-url`, `auth-signin` 인증 연동 확인

### NGINX 내부 설정 반영 확인

> `kubectl exec ... -- cat /etc/nginx/nginx.conf | grep -A5 "limit_req"`

![NGINX 설정](https://github.com/user-attachments/assets/53d622be-b213-452b-8fb3-d418d95cae45)

- `limit_req_zone` rate=10r/s 반영 확인
- `limit_req burst=20 nodelay` 적용 확인

---

## 5. 테스트 결과

### 테스트 시나리오

| # | 시나리오 | 설명 |
|---|---------|------|
| 1 | 정상 범위 요청 | 1초당 8개 요청 전송 → 전부 허용 확인 |
| 2 | 버스트 요청 | 30개 동시 전송 → 429 차단 확인 |
| 3 | 회복 확인 | 2초 대기 후 정상 응답 확인 |

### 테스트 실행


> 'PYTHONIOENCODING=utf-8 python3 test/test_rate_limit.py'

![테스트 결과](https://github.com/user-attachments/assets/e7854503-8ec8-4e20-bb96-a7e7ea0bf963)

| # | 테스트 항목 | 결과 |
|---|----------|------|
| 1 | 정상 범위 요청 (8개, 1초당) | 8/8 HTTP 200 통과 |
| 2 | 버스트 요청 30개 동시 전송 | HTTP 429 5개 차단 |
| 3 | Rate Limit 회복 (2초 대기 후) | HTTP 200 정상 응답 |

---

## 6. 관련 파일

- `ingress-security/nginx-ingress-security.yaml`
- `test/test_rate_limit.py`