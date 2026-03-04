# 🔐 JWT Auth Bypass Test

> 본 페이지는 JWT 인증 체계 구축 과정과 비정상 토큰 요청에 대한 보안 검증 결과를 기록합니다.

---

## 1. 📋 작업 배경 및 목적

K8s 환경에서 FastAPI + MariaDB 기반 보안 AI 게이트웨이 구축 중
JWT 로그인 인증이 하드코딩으로 되어 있어 실제 DB 기반 인증으로 교체 필요.

| 항목 | 변경 전 | 변경 후 |
|------|---------|---------|
| 인증 방식 | 하드코딩 (admin/1234) | MariaDB users 테이블 연동 |
| 비밀번호 처리 | 평문 비교 | bcrypt 해싱 및 검증 |
| JWT 시크릿 키 | 18바이트 | 32바이트로 보안 강화 |
| 로그 저장 | 미구현 | chat_logs 테이블 생성 |
| 암호화 통신 | 미적용 | CryptoJS AES (OpenSSL EVP) |
| Ingress 포트 | 8000 | 80 (오류 수정) |
| 이미지 버전 | - | parkseowoo/secure-api:v7.0 |

---

## 2. 🔧 구현 내용

### 인증 시스템 개선

**MariaDB 연동 bcrypt 인증:**
- 하드코딩 admin/1234 완전 제거
- users 테이블 기반 동적 사용자 조회
- bcrypt로 해싱된 비밀번호 검증 적용

**JWT 보안 강화:**
- 시크릿 키 18바이트 → 32바이트로 확장
- HS256 알고리즘 유지, 키 엔트로피 향상
- exp 클레임 설정으로 토큰 만료 시간 관리
- 페이로드에 민감 정보 제외, 식별자 및 권한 정보만 포함

### 데이터 저장 구조

**chat_logs 테이블:**

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | UUID | 기본키 |
| user_message | TEXT | AES-256 암호화된 사용자 질의 |
| ai_response | TEXT | AES-256 암호화된 AI 응답 |
| created_at | TIMESTAMP | 생성 시각 |

### 암호화 통신

- CryptoJS AES (OpenSSL EVP 방식) 적용
- 웹 UI ↔ FastAPI 간 전송 데이터 암호화
- 프론트엔드에서 암호화 후 전송 → 서버에서 복호화 처리

### 웹 UI 개선

- 로그인 화면 추가 (http://ai.seowoo.local:32564)
- JWT 토큰 자동 저장 및 요청 헤더 자동 전송 구현

---

## 3. 🔄 구현 순서
```
1. MariaDB users 테이블 연동 bcrypt 비밀번호 검증 로그인 구현
        ↓
2. 하드코딩 admin/1234 제거 → DB 기반 인증으로 교체
        ↓
3. JWT 시크릿 키 32바이트로 보안 강화
        ↓
4. chat_logs 테이블 생성 및 대화 저장 기능 추가
        ↓
5. CryptoJS AES 암호화 적용 웹 UI 로그인 화면 구현
        ↓
6. K8s Ingress 포트 설정 수정 (8000 → 80)
        ↓
7. DockerHub parkseowoo/secure-api:v7.0 배포 완료
```

---

## 4. 🧪 JWT 보안 테스트

### 테스트 환경

| 항목 | 내용 |
|------|------|
| 테스트 대상 | FastAPI JWT 인증 미들웨어 |
| 인증 방식 | Bearer Token (HS256) |
| 테스트 도구 | curl / Postman |
| 접속 주소 | http://ai.seowoo.local:32564 |

### 인증 흐름
```
클라이언트 요청 (Bearer Token)
       ↓
Nginx Ingress Rate Limiting 검사
       ↓
FastAPI JWT 미들웨어 검증
  ├─ 서명 검증 실패 → 401 Unauthorized
  ├─ 토큰 만료 → 401 Unauthorized
  └─ 검증 성공 → Groq API 호출 허용
```

### 테스트 케이스

**Case 1. 정상 토큰으로 접근 (기준 케이스)**
```bash
curl -X POST http://ai.seowoo.local:32564/chat \
  -H "Authorization: Bearer <valid_token>" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "hello"}'
```

| 항목 | 결과 |
|------|------|
| HTTP 응답 코드 | 200 OK |
| Groq API 호출 여부 | ✅ 정상 호출 |

---

**Case 2. 만료된 토큰으로 접근**
```bash
curl -X POST http://ai.seowoo.local:32564/chat \
  -H "Authorization: Bearer <expired_token>" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "hello"}'
```
```json
{
  "detail": "Token has expired"
}
```

| 항목 | 결과 |
|------|------|
| HTTP 응답 코드 | 401 Unauthorized |
| 차단 위치 | FastAPI JWT 미들웨어 |
| Groq API 호출 여부 | ❌ 미호출 (사전 차단) |

---

**Case 3. 잘못된 서명 토큰으로 접근**
```bash
curl -X POST http://ai.seowoo.local:32564/chat \
  -H "Authorization: Bearer <invalid_signature_token>" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "hello"}'
```
```json
{
  "detail": "Invalid token signature"
}
```

| 항목 | 결과 |
|------|------|
| HTTP 응답 코드 | 401 Unauthorized |
| 차단 위치 | FastAPI JWT 미들웨어 |
| Groq API 호출 여부 | ❌ 미호출 (사전 차단) |

---

### 검증 결과 요약

| 테스트 케이스 | 기대 응답 | 실제 응답 | 결과 |
|-------------|----------|----------|------|
| 정상 토큰 접근 | 200 OK | 200 OK | ✅ 인증 성공 |
| 만료된 토큰 접근 | 401 Unauthorized | 401 Unauthorized | ✅ 인증 실패 (정상 차단) |
| 잘못된 서명 토큰 접근 | 401 Unauthorized | 401 Unauthorized | ✅ 인증 실패 (정상 차단) |

---

## 5. ✅ 최종 동작 확인

| 항목 | 결과 |
|------|------|
| http://ai.seowoo.local:32564 접속 | ✅ 로그인 화면 정상 출력 |
| seowoo 계정 로그인 | ✅ JWT 토큰 발급 성공 |
| AES 암호화 메시지 전송 | ✅ AI 응답 정상 수신 |
| K8s 파드 상태 | ✅ Running |
| DB users 테이블 | ✅ bcrypt 해시 정상 저장 |

### 스크린샷

**로그인 성공 후 채팅 화면**

<img width="898" height="613" alt="Image" src="https://github.com/user-attachments/assets/6c5e77e9-1932-4453-8469-549435ae1ff2" />

seowoo 계정으로 로그인 후 AI 대화 화면

**웹 UI 로그인 화면**


<img width="488" height="352" alt="Image" src="https://github.com/user-attachments/assets/f1309a01-9901-4f60-89fd-17cb04f2318f" />

http://ai.seowoo.local:32564 접속 화면
**kubectl get pods**

<img width="564" height="82" alt="Image" src="https://github.com/user-attachments/assets/0e2f5928-f4b3-4754-a381-1cc9c0cc8248" />

파드 Running 상태 터미널 화면
**DB users 테이블**

<img width="823" height="122" alt="Image" src="https://github.com/user-attachments/assets/ef991bb9-c05a-48a2-8b99-24f6ba161003" />

bcrypt 해시가 저장된 SELECT 결과 터미널 화면

---

## 6. 🔍 핵심 발견사항

하드코딩 인증 제거 및 DB 기반 인증 전환으로
실제 운영 환경 수준의 보안 인증 체계를 구축했습니다.
JWT 미들웨어가 Groq API 호출 이전 단계에서
만료 토큰 및 서명 위조 토큰을 완전히 차단함을 실증하여
불필요한 AI 추론 비용 발생 및 무단 접근을 원천 차단합니다.