# 📡 API Specification

> Secure AI Gateway API의 엔드포인트 명세서.
> 모든 요청은 Nginx Ingress를 통해 `ai.seowoo.local` 로 진입한다.

---

## Base URL
```
http://ai.seowoo.local
```

---

## 인증 방식

JWT Bearer Token 방식을 사용한다.
`/login` 으로 토큰 발급 후 요청 헤더에 포함한다.
```
Authorization: Bearer <access_token>
```

---

## 엔드포인트 목록

| 메서드 | 경로 | 인증 필요 | 설명 |
|--------|------|-----------|------|
| GET | `/` | ❌ | 메인 페이지 |
| POST | `/login` | ❌ | JWT 토큰 발급 |
| POST | `/ask` | ✅ | AI 질문 요청 |

---

## 1. GET /

메인 HTML 페이지를 반환한다.

### Request
```
GET / HTTP/1.1
Host: ai.seowoo.local
```

### Response
```
HTTP/1.1 200 OK
Content-Type: text/html
```

---

## 2. POST /login

사용자 인증 후 JWT Access Token을 발급한다.
비밀번호는 SHA-256으로 해시되어 DB와 비교된다.

### Request
```json
POST /login HTTP/1.1
Host: ai.seowoo.local
Content-Type: application/json

{
  "username": "seowoo",
  "password": "your_password"
}
```

### Response — 성공 (200)
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

### Response — 실패 (401)
```json
{
  "detail": "login failed"
}
```

### 토큰 유효시간
| 항목 | 값 |
|------|-----|
| 알고리즘 | HS256 |
| 만료 시간 | 발급 후 30분 |

---

## 3. POST /ask

AES-256으로 암호화된 질문을 전송하면
Groq Cloud LLM이 응답을 생성하여 반환한다.
대화 내용은 암호화된 상태로 MariaDB에 저장된다.

### Request
```json
POST /ask HTTP/1.1
Host: ai.seowoo.local
Content-Type: application/json

{
  "data": "U2FsdGVkX19ykS+kEfVOGO58TVKi..."
}
```

> 💡 `data` 필드는 AES-256으로 암호화된 질문 텍스트

### 암호화 방법 (클라이언트 측)
```python
import os, base64, hashlib
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

def encrypt_aes(plain_text, password):
    salt = os.urandom(8)
    key_iv = b""
    prev = b""
    while len(key_iv) < 48:
        prev = hashlib.md5(prev + password.encode() + salt).digest()
        key_iv += prev
    key = key_iv[:32]
    iv = key_iv[32:48]
    cipher = AES.new(key, AES.MODE_CBC, iv)
    encrypted = cipher.encrypt(pad(plain_text.encode('utf-8'), AES.block_size))
    return base64.b64encode(b'Salted__' + salt + encrypted).decode('utf-8')
```

### Response — 성공 (200)
```json
{
  "response": "AI가 생성한 응답 텍스트"
}
```

### Response — 실패 케이스

| 상태코드 | 원인 | 응답 |
|----------|------|------|
| 400 | 복호화 실패 (잘못된 암호화) | `{"detail": "복호화에 실패했습니다."}` |
| 401 | JWT 토큰 만료 | `{"detail": "토큰이 만료되었습니다."}` |
| 429 | Rate Limit 초과 | Nginx Ingress 차단 |
| 500 | 서버 내부 오류 | `{"detail": "오류 메시지"}` |

---

## 요청 흐름 요약
```
클라이언트
    │
    │ 1. POST /login → JWT 토큰 발급
    │ 2. 질문 AES-256 암호화
    │ 3. POST /ask (암호화된 데이터 전송)
    ▼
Nginx Ingress (Rate Limiting 검사)
    │
    ▼
FastAPI (JWT 검증 → AES 복호화 → Groq 호출)
    │
    ▼
Groq Cloud LLM 응답
    │
    ▼
AES-256 암호화 후 MariaDB 저장
    │
    ▼
클라이언트에 JSON 응답 반환
```

---

## 테스트 예시 (curl)
```bash
# 1. 로그인 및 토큰 발급
curl -X POST http://ai.seowoo.local/login \
  -H "Content-Type: application/json" \
  -d '{"username": "seowoo", "password": "your_password"}'
```

### 테스트 결과
<img width="647" height="85" alt="{FA250927-B84A-46D8-A04E-51CB1DACCE10}" src="https://github.com/user-attachments/assets/c91162b4-e534-4dea-8e94-89e03b4a4f5c" />


암호화된 질문 "Hello, what is Kubernetes?" 를 전송했을 때
Groq Cloud LLM이 생성한 응답이
JSON 형태로 정상 반환된 것을 확인할 수 있다.

- 요청: AES-256으로 암호화된 질문 전송
- 응답: Kubernetes 개요, 핵심 기능, 컴포넌트 설명 포함
- 상태: HTTP 200 정상 응답 
- DB 저장: 응답 내용 AES-256 암호화 후 MariaDB에 저장 완료

# 2. 암호화된 질문 전송
```bash
curl -X POST http://ai.seowoo.local/ask \
  -H "Content-Type: application/json" \
  -d '{"data": "U2FsdGVkX19ykS+kEfVOGO58..."}'
```
### 테스트 결과
<img width="647" height="158" alt="{9B2C656A-E210-474B-8645-7C379AC2F359}" src="https://github.com/user-attachments/assets/e2f0cafc-ea54-4611-8ffc-2bf73a6a13c4" />

user_message와 ai_response 모두 AES-256으로 암호화된 상태로
MariaDB에 저장된 것을 확인할 수 있다.

암호화된 데이터는 U2FsdGVkX1 로 시작하는 OpenSSL Salted 포맷으로,
올바른 키 없이는 원문 복호화가 절대 불가능하다.



---
[◀ Previous](Operations) | [Archive](Home) | [Next ▶](Troubleshooting)
