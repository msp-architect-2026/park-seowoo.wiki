📱 Application Design (FastAPI & Groq AI 연동)
본 페이지는 시스템의 핵심 비즈니스 로직인 FastAPI 서버와 Groq AI의 연동 구조 및 보안 설계를 다룹니다.

1. 🚀 비동기 기반 AI 추론 설계 (Core Logic)
단순한 API 호출이 아닌, 고가용성 확보를 위한 Async 아키텍처를 적용했습니다.

비동기 처리 (Async/Await): FastAPI의 async def를 활용하여 Groq API 호출 시 발생하는 네트워크 I/O 대기 시간 동안 이벤트 루프가 다른 클라이언트의 요청을 처리하도록 설계했습니다.

Groq Cloud API 최적화: Llama 3.1 8B 모델의 초고속 추론 성능(TPS)을 극대화하기 위해 전용 SDK를 연동하여 실시간 대화 환경을 구현했습니다.

환경 변수 보안: API Key 및 중요 설정값은 .env 파일과 Kubernetes Secret을 연동하여 코드 내 노출을 원천 차단했습니다.

2. 🛡️ 보안 통합 데이터 흐름 (Secure Data Flow)
사용자의 요청이 AI 모델에 도달하기 전까지의 단계별 검증 프로세스입니다.

인증 확인 (JWT Auth): 요청 헤더의 Bearer 토큰을 검증하여 인가된 사용자 여부 판별.

데이터 복호화 (AES-256): 전송 중 암호화된 프롬프트 데이터를 서버 내부 키로 안전하게 복호화.

AI 추론 (Groq API): 복호화된 원문을 Groq 모델로 전달하여 결과 생성.

로그 기록 (MariaDB): 질의 내역 및 성능 지표(Latency)를 DB에 기록하여 가시성 확보.

3. 💡 기술적 의의 (Technical Rationale)
제로 트러스트 실현: AI 서비스의 핵심 로직에 인증과 암호화 계층을 직접 통합하여 내부망 위협까지 고려한 보안 모델을 구축했습니다.

확장 가능성: 무상태(Stateless) 방식의 API 설계를 통해 향후 쿠버네티스 노드 확장에 유연하게 대응할 수 있는 기반을 마련했습니다.