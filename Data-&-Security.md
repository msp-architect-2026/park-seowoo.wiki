#  Data & Security (암호화 명세 및 ERD)

---

## 1.  암호화 및 인증 명세 (Security Specification)

### A. AES-256 (Advanced Encryption Standard)

| 항목 | 내용 |
|------|------|
| 적용 대상 | 사용자 질의 데이터(Prompt) 및 AI 응답 결과 |
| 라이브러리 | Python Cryptography (Fernet) |
| 암호화 모드 | CBC (Cipher Block Chaining) |
| 키 관리 | Kubernetes Secret으로 암호화 키 안전하게 관리 |
| 저장 방식 | 암호화된 바이너리 형태로 PostgreSQL에 저장 |

**선정 근거:**
K8s 클러스터 내부 네트워크 통신 중 발생할 수 있는 데이터 탈취(Sniffing) 및
DB 침해 사고 시 원문 노출을 방지하기 위해 대칭키 암호화 표준인 AES-256을 채택.
Fernet은 AES-256-CBC + HMAC-SHA256을 결합하여 기밀성과 무결성을 동시에 보장합니다.

---

### B. JWT (JSON Web Token)

| 항목 | 내용 |
|------|------|
| 적용 대상 | API 접근 권한 제어 및 사용자 인증 |
| 알고리즘 | HS256 |
| 인증 방식 | Stateless (무상태) Bearer Token |
| 만료 시간 | Exp 클레임 설정으로 토큰 탈취 위험 최소화 |
| 페이로드 | 민감 정보 제외, 식별자 및 권한 정보만 포함 |

**선정 근거:**
MSA 환경에서 각 노드가 개별적으로 세션을 관리하지 않아도 되도록
무상태(Stateless) 인증 방식을 채택. 워커 노드 확장(Scaling) 시에도
인증 서버 병목 현상을 원천 차단합니다.

**인증 흐름:**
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

---

## 2.  데이터베이스 설계 (ERD)

### 테이블 구조

**users**
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | UUID | 기본키 |
| username | VARCHAR | 사용자명 |
| hashed_password | VARCHAR | 해시 처리된 패스워드 |
| created_at | TIMESTAMP | 생성 시각 |

**chat_logs**
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | UUID | 기본키 |
| user_id | UUID | users 외래키 |
| encrypted_prompt | BYTEA | AES-256 암호화된 질의 데이터 |
| encrypted_response | BYTEA | AES-256 암호화된 AI 응답 |
| created_at | TIMESTAMP | 생성 시각 |

**보안 설계 특징:**
DB 침해 사고 발생 시에도 원문 노출을 방지하기 위해
chat_logs 테이블의 모든 프롬프트 및 응답은 암호화된 형태로 저장됩니다.

---

## 3.  기술적 타당성 (Technical Rationale)

**Zero Trust 원칙:**
내부망에서도 모든 데이터는 암호화되어야 한다는 원칙에 따라 설계.
Calico Network Policy로 파드 간 비인가 횡단 이동을 전면 차단하며,
명시적으로 허용된 통신 경로(FastAPI ↔ PostgreSQL) 외 모든 접근을 기본 거부합니다.

**운영 효율성:**
인증 정보를 DB가 아닌 토큰(JWT)에 담아 전달함으로써
워커 노드 확장 시에도 인증 서버 병목 현상을 원천 차단합니다.

**관측성 확보:**
모든 보안 이벤트와 API 성능 지표를 DB에 기록하여
Prometheus / Grafana 시각화의 정량적 근거 데이터로 활용합니다.

---

## 4.  보안 레이어 전체 흐름
```
외부 요청
    ↓
Nginx Ingress (SSL/TLS 종단 + Rate Limiting)
    ↓
JWT 인증 미들웨어 (FastAPI)
    ↓
Groq Cloud API 호출
    ↓
AI 응답 → AES-256 암호화 (Fernet)
    ↓
PostgreSQL 암호화 저장 (Kubernetes Secret 키 관리)
    ↓
Prometheus 메트릭 수집 → Grafana 시각화
```


---
[◀ Previous](Application-Design) | [Archive](Home) | [Next ▶](DDoS-Attack-&-Defense)