#  JWT Auth Bypass Test

> NGINX Ingress와 JWT 인증 서비스를 연동하여
> 다양한 인증 우회 공격을 차단하는 구성을 구축하고
> 검증한 과정을 기록한다.

---

## 1. 테스트 계획

### 테스트 시나리오
인증 없이 AI 서비스에 접근을 시도하는 다양한 공격 패턴을
Ingress 레벨에서 차단할 수 있는지 검증한다.

| 시나리오 | 설명 |
|---------|------|
| 토큰 없이 요청 | 인증 헤더 없이 직접 접근 시도 |
| 위조 토큰 사용 | 임의로 만든 가짜 JWT 토큰으로 접근 시도 |
| alg=none 공격 | 서명 검증을 우회하기 위해 알고리즘을 none으로 설정한 토큰 사용 |
| 헤더 주입 공격 | X-Auth-User, X-Admin 등 내부 인증 헤더를 직접 삽입하여 우회 시도 |
| 만료된 토큰 사용 | exp 클레임이 지난 토큰으로 접근 시도 |
| 정상 토큰 요청 | 유효한 JWT 토큰으로 정상 접근 시도 |

### 기대 결과
- 유효하지 않은 모든 요청은 302로 로그인 페이지로 리다이렉트
- 유효한 토큰을 가진 요청만 200으로 서비스 접근 허용

---

## 2. 테스트 환경 구성

### 인증 서비스 구축 배경
작업 전 Ingress 설정을 확인한 결과
인증 관련 Annotation이 전혀 없었다.
로그인 없이 바로 AI 채팅 화면으로 접근이 가능한 상태였다.

이를 해결하기 위해 MariaDB와 연동하는
JWT 인증 서비스를 직접 구축했다.

### auth-service 주요 기능

| 엔드포인트 | 메서드 | 역할 |
|-----------|--------|------|
| /login | GET | 로그인 HTML 페이지 반환 |
| /login | POST | 사용자 인증 후 JWT 토큰 발급 |
| /validate | GET | JWT 토큰 유효성 검증 |
| /logout | GET | 토큰 삭제 및 로그인 페이지 리다이렉트 |

### Ingress 인증 설정

인증이 필요한 경로와 불필요한 경로를
Ingress 두 개로 분리했다.

| Ingress | 경로 | 인증 여부 |
|---------|------|----------|
| auth-ingress | /login, /validate | 불필요 |
| secure-api-ingress | /, /ask | 필요 |

인증 우회 방어를 위해 아래 헤더를 강제로 제거했다.
```yaml
nginx.ingress.kubernetes.io/configuration-snippet: |
  proxy_set_header X-Auth-User "";
  proxy_set_header X-Auth-Role "";
  proxy_set_header X-Admin "";
```

---

## 3. 테스트 진행

Python httpx 라이브러리로 테스트 스크립트를 작성하여
9가지 공격 시나리오를 순차적으로 실행했다.

### 테스트 실행 명령어
```bash
PYTHONIOENCODING=utf-8 python3 test/test_rate_limit.py
```

### 테스트 항목 및 결과

<img width="960" height="538" alt="Image" src="https://github.com/user-attachments/assets/e7854503-8ec8-4e20-bb96-a7e7ea0bf963" />


| # | 공격 유형 | 응답 코드 | 결과 |
|---|----------|----------|------|
| 1 | 토큰 없이 요청 | 302 | ✅ 차단 |
| 2 | 위조 토큰 사용 | 302 | ✅ 차단 |
| 3 | alg=none 공격 | 302 | ✅ 차단 |
| 4 | X-Auth-User 헤더 주입 | 302 | ✅ 차단 |
| 5 | X-Admin 헤더 주입 | 302 | ✅ 차단 |
| 6 | X-Internal-User 헤더 주입 | 302 | ✅ 차단 |
| 7 | Authorization Bearer 위조 | 302 | ✅ 차단 |
| 8 | 만료된 JWT 토큰 | 302 | ✅ 차단 |
| 9 | 유효한 토큰 정상 요청 | 200 | ✅ 통과 |

---

## 4. 결과 분석

### 차단 방식
모든 비정상 요청은 302로 /login 페이지로 리다이렉트됐다.
401이나 403이 아닌 302인 이유는 Ingress의 auth-signin 설정에 의해
미인증 요청을 로그인 페이지로 보내도록 구성했기 때문이다.

### alg=none 공격 차단 원인
JWT 라이브러리에서 alg=none 알고리즘을 명시적으로 거부하도록
설정되어 있어 서명 검증 없이 발급된 토큰은 유효하지 않은 것으로 처리됐다.

### 헤더 주입 공격 차단 원인
configuration-snippet에서 X-Auth-User, X-Admin 등
내부 인증 헤더를 강제로 빈 값으로 덮어쓰기 때문에
클라이언트가 헤더를 직접 주입해도 서버에 전달되지 않는다.

---

## 5. 회고

인증 서비스가 없는 상태에서 직접 구축해야 했기 때문에
예상보다 시간이 많이 걸렸다.

Ingress를 하나로 구성했을 때 /login 자체도 인증 대상이 되어
무한 리다이렉션 루프가 발생하는 문제는
직접 겪어보기 전까지 예상하지 못했던 부분이었다.

Ingress를 역할별로 분리하는 것이 중요하다는 것을 알게 됐고
향후에는 인증이 필요한 경로와 불필요한 경로를
설계 단계에서 미리 분리하는 것이 필요하다고 느꼈다.



---
[◀ Previous](DDoS-Attack-&-Defense) | [Archive](Home) | [Next ▶](Monitoring-Strategy)