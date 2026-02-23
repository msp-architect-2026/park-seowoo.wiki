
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


4. 인프라 아키텍처 (Infra Archi)

Kubernetes 기반의 제로 트러스트 보안 인프라 구성입니다.

> Network Security: Calico CNI의 Network Policy를 활용하여 DB 파드를 외부로부터 완전히 격리하고 오직 API 파드의 통신만 허용합니다.

> Traffic Control: Nginx Ingress Controller를 통해 비정상적인 트래픽을 차단하고 서버 자원을 보호합니다.

> Runtime: 표준 containerd를 사용하여 클라우드 네이티브 환경의 안정성을 확보했습니다.

5. 애플리케이션 아키텍처 (App Archi)

> 최신 AI 기술과 보안 로직의 통합 구조입니다.

> Framework: Python Flask

> AI Integration: 기존 google-generativeai 라이브러리에서 최신 google-genai SDK로 마이그레이션하여 비동기 처리 및 성능을 최적화했습니다.

> Secret Management: API_KEY와 ENCRYPTION_KEY는 코드에 노출하지 않고 K8s Secret을 통해 환경변수로 안전하게 주입받습니다.
