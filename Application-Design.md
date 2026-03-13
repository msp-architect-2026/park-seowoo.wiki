# Application Design (FastAPI & Groq AI 연동)

> 본 페이지는 시스템의 핵심 비즈니스 로직인 FastAPI 서버와 Groq AI의 연동 구조 및 보안 설계를 다룹니다.

---

## 1.  비동기 기반 AI 추론 설계 (Core Logic)

### 아키텍처 개요

| 항목 | 내용 |
|------|------|
| 프레임워크 | FastAPI (Python Async) |
| AI 모델 | Groq Cloud - Llama 3.1 8B |
| 처리 방식 | 비동기 (Async/Await) |
| API Key 관리 | Kubernetes Secret + .env 연동 |

### 비동기 처리 (Async/Await)

FastAPI의 `async def`를 활용하여 Groq API 호출 시 발생하는
네트워크 I/O 대기 시간 동안 이벤트 루프가 다른 클라이언트 요청을
동시에 처리하도록 설계했습니다.
```python
@app.post("/chat")
async def chat(request: ChatRequest, token: str = Depends(verify_jwt)):
    decrypted_prompt = decrypt_aes256(request.encrypted_prompt)
    response = await groq_client.chat.completions.create(
        model="llama-3.1-8b-instant",
        messages=[{"role": "user", "content": decrypted_prompt}]
    )
    encrypted_response = encrypt_aes256(response.choices[0].message.content)
    await save_log(token.user_id, request.encrypted_prompt, encrypted_response)
    return {"response": encrypted_response}
```

### Groq Cloud API 최적화

Llama 3.1 8B 모델의 초고속 추론 성능(TPS)을 극대화하기 위해
Groq 전용 Python SDK를 비동기 모드로 연동하여 실시간 대화 환경을 구현했습니다.

### 환경 변수 보안

API Key 및 중요 설정값은 `.env` 파일과 Kubernetes Secret을 연동하여
코드 내 직접 노출을 원천 차단했습니다.
```yaml
# Kubernetes Secret 예시
apiVersion: v1
kind: Secret
metadata:
  name: groq-api-secret
type: Opaque
data:
  GROQ_API_KEY: <base64-encoded-key>
  AES_SECRET_KEY: <base64-encoded-key>
```

---

## 2.  보안 통합 데이터 흐름 (Secure Data Flow)

### 단계별 요청 처리 흐름
```
① 클라이언트 요청 (HTTPS)
         ↓
② Nginx Ingress
   ├─ SSL/TLS 복호화
   └─ Rate Limiting 검사 → 초과 시 429 반환
         ↓
③ JWT 인증 미들웨어 (FastAPI)
   ├─ Bearer Token 서명 검증
   ├─ 토큰 만료 시간 확인
   └─ 실패 시 401 Unauthorized 반환
         ↓
④ 데이터 복호화 (AES-256)
   └─ Kubernetes Secret에서 키 로드 후 프롬프트 복호화
         ↓
⑤ Groq Cloud API 비동기 호출
   └─ Llama 3.1 8B 모델 추론
         ↓
⑥ AI 응답 AES-256 암호화
         ↓
⑦ PostgreSQL 로그 저장
   └─ 질의 내역 + Latency 지표 기록
         ↓
⑧ 클라이언트에 암호화된 JSON 응답 반환
         ↓
⑨ Prometheus 메트릭 수집
   └─ Grafana 대시보드 시각화
```

### 단계별 보안 처리 명세

| 단계 | 처리 내용 | 실패 시 응답 |
|------|----------|-------------|
| Rate Limiting | 임계치 초과 요청 차단 | 429 Too Many Requests |
| JWT 검증 | Bearer Token 서명 및 만료 확인 | 401 Unauthorized |
| AES-256 복호화 | 암호화된 프롬프트 복호화 | 400 Bad Request |
| Groq API 호출 | 비동기 AI 추론 | 502 Bad Gateway |
| 로그 암호화 저장 | 응답 재암호화 후 DB 저장 | 내부 처리 |

---

## 3. 기술적 의의 (Technical Rationale)

**Zero Trust 실현:**
AI 서비스 핵심 로직에 인증(JWT)과 암호화(AES-256) 계층을 직접 통합하여
내부망 위협까지 고려한 보안 모델을 구축했습니다.
Calico Network Policy와 결합하여 FastAPI ↔ PostgreSQL 간
명시적으로 허용된 통신 외 모든 접근을 기본 거부합니다.

**확장 가능성:**
Stateless 방식의 API 설계를 통해 K8s 워커 노드 확장(Scaling) 시에도
인증 서버 병목 없이 유연하게 대응할 수 있는 기반을 마련했습니다.

**성능 최적화:**
동기(Sync) 방식 대비 Async 처리를 통해 동시 요청 처리량을 극대화하고
Groq의 초고속 추론 성능을 최대한 활용합니다.


---
[◀ Previous](System-Architecture) | [Archive](Home) | [Next ▶](Data-&-Security)