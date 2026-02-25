
# 📱 UI/UX & Data Flow

본 시스템은 보안 API 게이트웨이로서, 사용자 요청이 유입되어 안전하게 처리되고 응답되기까지의 전 과정을 보안 중심으로 설계하였습니다.

---

## 🔄 1. 사용자 시나리오 및 데이터 흐름 (User Scenario)

사용자의 질의가 보안 계층을 통과하여 암호화 저장되기까지의 5단계 프로세스입니다.

1. **질문 전송 (Request)**: 사용자가 웹/앱 인터페이스를 통해 질문(`message`)을 전송합니다.
2. **트래픽 필터링 (Ingress)**: **Nginx Ingress**가 트래픽을 수신, 설정된 **Rate Limit**을 체크하여 비정상적 대량 요청을 차단하고 백엔드로 전달합니다.
3. **AI 추론 (Inference)**: **FastAPI** 백엔드가 최신 **Groq SDK**를 호출하여 초고속으로 답변을 생성합니다.
4. **즉시 암호화 (Encryption)**: 생성된 답변은 노출 방지를 위해 즉시 **Fernet(AES-256)** 알고리즘을 통해 암호화됩니다.
5. **응답 및 기록 (Response & Log)**: 암호화된 데이터는 사용자에게 최종 응답값으로 전달됨과 동시에 **PostgreSQL DB**에 안전하게 기록됩니다.



---

## 🏗️ 2. 시스템 아키텍처 (System Architecture)

<img width="1342" height="1277" alt="_C__Users_EZEN_Downloads_k8s-architecture html (1)" src="https://github.com/user-attachments/assets/e9f5cc30-fc33-40fb-815f-43b419baa563" />





# 🏗️ System Architecture Specification

본 프로젝트는 안정적인 웹 서비스 운영과 외부 공격으로부터의 인프라 보호를 위해 계층별 보안 아키텍처를 채택하고 있습니다.

---

## 🛡️ 1. 인프라 아키텍처 (Infra Architecture)
외부 위협으로부터 시스템 리소스를 보호하고 고가용성을 유지하기 위한 계층입니다.

### [ 웹 트래픽 게이트웨이 및 방어 체계 ]
* **Nginx Ingress Controller**
    * 웹 서비스의 단일 진입점으로서 SSL/TLS 암호화를 처리합니다.
    * **Rate Limiting** 설정을 통해 초과 유입되는 트래픽을 입구에서 차단하여, DDoS 공격 시 백엔드 리소스 고갈을 방지하는 핵심 방어선 역할을 수행합니다.
* **Kubernetes (Ubuntu 22.04 Cluster)**
    * 웹 서버의 가용성을 책임지는 컨트롤 타워입니다.
    * 공격 상황에서도 정상적인 파드(Pod) 상태를 유지하며, 트래픽 부하에 따라 복제본을 조절하여 서비스 연속성을 보장합니다.
* **Calico CNI**
    * 파드 간 통신 최적화 및 커널 레벨에서 강력한 **네트워크 보안 정책(Network Policy)**을 실행합니다.
    * 비정상적인 내부 접근 및 수평 이동(Lateral Movement)을 차단합니다.

### [ 통합 모니터링 및 공격 감지 ]
* **Prometheus & Grafana**
    * 시스템 상태를 실시간으로 시각화합니다.
    * DDoS 공격 시 발생하는 트래픽 급증 및 **HTTP 429(Too Many Requests)** 응답 비율을 모니터링하여 즉각적인 공격 판단 근거를 제공합니다.
* **Alertmanager (Telegram 연동)**
    * 보안 사고나 서비스 장애 발생 시 관리자에게 실시간 알림을 전송하여 골든타임 내 대응을 가능케 합니다.



---

## 💻 2. 애플리케이션 아키텍처 (App Architecture)
AI 서비스 연동과 실시간 트래픽 대응을 위한 소프트웨어 계층의 보안 로직입니다.

### [ AI 백엔드 및 서비스 검증 ]
* **FastAPI & Groq-AI SDK**
    * 최신 비동기 프레임워크를 통해 초저지연 요청 처리를 구현합니다.
    * DDoS 방어 실험 시 실제 응답 엔드포인트 역할을 수행하며, 인가된 요청에 대해서만 **Groq AI** 답변을 생성합니다.

### [ 심층 보안 및 데이터 보호 ]
* **Calico Network Policy (Micro-segmentation)**
    * 웹 서버가 점거당하는 최악의 시나리오에서도 내부 DB 파드로 위협이 확산되지 않도록 통신을 미세하게 격리합니다.
* **AES-256 (Fernet) Encryption**
    * 모든 대화 데이터와 AI 답변을 저장 직전 암호화합니다.
    * DB 접근 권한이 노출되더라도 실제 데이터의 기밀성을 완벽하게 유지합니다.
* **K8s Secret & JWT (JSON Web Token)**
    * JWT를 통해 각 요청의 신원을 검증하여 비정상적인 대량 요청을 인증 단계에서 필터링합니다.
    * 핵심 인증 키와 API Key는 **Kubernetes Secret**을 통해 안전하게 은닉 관리됩니다.

# 📂 API Specification
> **사용자와 시스템 간의 보안 인터페이스 정의서입니다.**

본 API는 모든 요청에 대해 **JWT 인증**을 요구하며, 보안을 위해 모든 응답 데이터는 **AES-256**으로 암호화되어 전달됩니다.

---

<html>
<body>

<!--StartFragment--><html><head></head><body>
구분 | 상세 내용
-- | --
Endpoint | /query
Method | POST
Request JSON | {"message": "질문 내용"}
Response JSON | {"response": "암호화된 결과값"}
적용 보안 기술 | Nginx Ingress Rate Limit, SSL/TLS, Fernet Encryption

</body></html><!--EndFragment-->
</body>
</html>

# 🗄️ Database Design (ERD)
> **데이터 유출 시에도 개인정보와 대화 기밀성을 유지하기 위한 암호화 중심 설계입니다.**

본 시스템은 모든 사용자의 질의 내용과 AI의 응답을 평문으로 저장하지 않고, **AES-256(Fernet)** 알고리즘을 통해 암호화된 바이너리/텍스트 형태로 보관합니다.

---
<html>
<body>

<!--StartFragment--><html><head></head><body>
분류 | 상세 내용 | 주요 특징
-- | -- | --
인프라 (Infra) | K8s + Calico CNI | Network Policy를 통한 DB 격리 및 파드 보안
게이트웨이 | Nginx Ingress | Rate Limiting 적용으로 AI API 비용 폭증 방지
AI SDK | Groq-AI | 최신 SDK 마이그레이션을 통한 비동기 성능 최적화
보안 (Security) | cryptography.fernet | 데이터 저장 및 전송 시 AES-256 대칭키 암호화

</body></html><!--EndFragment-->
</body>
</html>