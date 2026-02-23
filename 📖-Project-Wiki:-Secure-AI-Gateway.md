
1. 화면 구성 및 데이터 흐름 (UI/UX & Flow)
본 시스템은 보안 API 게이트웨이로, 사용자의 요청이 안전하게 처리되는 프로세스를 중심으로 설계되었습니다.

사용자 시나리오:

* 사용자가 웹/앱을 통해 질문(message)을 전송합니다.

* Nginx Ingress가 트래픽을 수신하여 Rate Limit(비용 보호)을 체크하고 백엔드로 전달합니다.

* Flask API가 최신 Gemini SDK를 통해 답변을 생성합니다.

* 생성된 답변은 즉시 Fernet(AES-256) 알고리즘으로 암호화됩니다.

* 암호화된 데이터는 사용자에게 응답값으로 전달됨과 동시에 DB에 안전하게 기록됩니다.

2. API 명세 (API Specification)

사용자와 시스템 간의 인터페이스 정의입니다.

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
3. 데이터베이스 설계 (ERD)

데이터 유출 시에도 기밀성을 유지할 수 있도록 설계되었습니다.

<html>
<body>

<!--StartFragment--><html><head></head><body>
분류 | 상세 내용 | 주요 특징
-- | -- | --
인프라 (Infra) | K8s + Calico CNI | Network Policy를 통한 DB 격리 및 파드 보안
게이트웨이 | Nginx Ingress | Rate Limiting 적용으로 AI API 비용 폭증 방지
AI SDK | google-genai | 최신 SDK 마이그레이션을 통한 비동기 성능 최적화
보안 (Security) | cryptography.fernet | 데이터 저장 및 전송 시 AES-256 대칭키 암호화

</body></html><!--EndFragment-->
</body>
</html>


🏗️ 4. 인프라 아키텍처 (Infra Architecture)
안정적인 웹 서비스 운영과 외부 공격으로부터의 인프라 보호 계층입니다.

🛡️[ 웹 트래픽 게이트웨이 및 방어 체계 ]

Nginx Ingress Controller: 웹 서비스의 단일 진입점으로서 SSL/TLS 암호화를 처리하며, 특히 Rate Limiting 설정을 통해 초과 유입되는 트래픽을 입구에서 차단합니다. 이는 DDoS 공격 시 백엔드 리소스 고갈을 방지하는 핵심 방어선 역할을 합니다.

K8s (Ubuntu 22.04): 웹 서버의 가용성을 책임지는 컨트롤 타워입니다. 공격 상황에서도 정상적인 파드의 상태를 유지하며, 필요시 복제본을 늘려 트래픽 부하에 대응합니다.

Calico CNI: 파드 간 통신을 최적화하고 커널 레벨에서 강력한 네트워크 보안 정책을 실행하여, 비정상적인 내부 접근을 차단합니다.

🎯[ 통합 모니터링 및 공격 감지 ]

Prometheus & Grafana: 웹 서비스의 상태를 실시간 시각화합니다. 특히 DDoS 공격 시 발생하는 트래픽 급증 및 HTTP 429(Too Many Requests) 응답 비율을 모니터링하여 공격 여부를 즉각 판단하는 가시성을 제공합니다.

Alertmanager (Telegram): 보안 사고나 서비스 장애 발생 시 관리자에게 즉시 알림을 전송하여, 실시간 공격 상황에 대한 골든타임 내 대응을 가능케 합니다.

💻 5. 애플리케이션 아키텍처 (App Architecture)
웹 기반 AI 서비스 연동과 실시간 트래픽 대응을 위한 보안 로직입니다.

[ AI 백엔드 및 서비스 검증 ]
FastAPI & google-genai SDK: 최신 비동기 프레임워크를 통해 웹 브라우저의 요청을 처리합니다. DDoS 방어 실험 시 실제 응답을 처리하는 엔드포인트 역할을 수행하며, 인가된 정상 요청에 대해서만 Gemini AI 답변을 안전하게 생성합니다.

[ 심층 보안 및 데이터 보호 ]
Calico Network Policy: 웹 서버가 공격자에게 점거당하더라도 내부 DB 파드로 위협이 확산되지 않도록 통신을 미세하게 격리(Micro-segmentation)합니다.

AES-256 (Fernet) Encryption: 저장되는 모든 데이터와 AI 답변을 암호화합니다. 공격으로 인해 데이터베이스 접근 권한이 노출되더라도 실제 내용의 기밀성은 완벽히 유지됩니다.

K8s Secret & JWT: 웹 인증에 필수적인 JWT를 사용하여 각 요청의 신원을 검증합니다. 비정상적인 대량 요청은 인증 단계에서 필터링되며, 핵심 인증 키는 Secret으로 안전하게 은닉 관리됩니다.