# 🛡️ Secure AI Gateway System
> **Kubernetes 기반 트래픽 제어 및 Groq Cloud API 데이터 보호 아키텍처**

![K8s](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-f55036?style=for-the-badge&logo=fastapi&logoColor=white)
![Security](https://img.shields.io/badge/AES--256-Encrypted-green?style=for-the-badge&logo=linux)
![JWT](https://img.shields.io/badge/JWT-Auth-black?style=for-the-badge&logo=jsonwebtokens)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

---

## 🎯 프로젝트 기획 의도

본 프로젝트는 초고속 AI 추론 엔진인 **Groq Cloud API**를 활용할 때 발생할 수 있는
**보안 취약점(DDoS 공격, 데이터 유출 등)**을 인프라 레벨에서 원천 차단하기 위해 기획되었습니다.
단순한 기능 구현을 넘어, 엔터프라이즈급 보안 인프라 구성을 목표로 합니다.

---

## 🚀 핵심 보안 메커니즘

1. **지능형 트래픽 제어**: Nginx Ingress의 Rate Limit 설정을 통한 DDoS 방어.
2. **제로 트러스트 네트워크**: Calico CNI Network Policy를 활용한 DB 파드 물리적 격리.
3. **데이터 기밀성 보장**: Fernet(AES-256) 알고리즘을 이용한 로그 데이터 암호화 저장.
4. **JWT 인증**: HS256 기반 Stateless 인증으로 비인가 접근 원천 차단.
5. **실시간 모니터링**: Prometheus + Grafana + Alertmanager → Telegram 알림 연동.

---

## 🏗️ 기술 스택

| 분류 | 기술 |
|------|------|
| **Infra** | Kubernetes (Ubuntu 22.04), Calico CNI, Nginx Ingress |
| **AI / Backend** | Groq Cloud API (Llama 3.1 8B), FastAPI, Python Async |
| **Security** | Calico Network Policy, AES-256 (Fernet), JWT (HS256), Kubernetes Secret |
| **Monitoring** | Prometheus, Grafana, Alertmanager, Telegram Bot |
| **Database** | PostgreSQL |

---

## 🗺️ 전체 시스템 흐름도 (Mermaid)
```mermaid
graph TD
    User((사용자))
    Ingress{Nginx Ingress}
    API[FastAPI Gateway]
    Auth[JWT / Secret]
    Groq[[Groq Cloud API]]
    DB[(PostgreSQL)]

    User -->|HTTPS 요청| Ingress
    Ingress -->|1. Rate Limit 체크| API
    API -.->|2. 신원 검증| Auth
    Auth -.-> API
    API ====>|3. 초고속 추론 요청| Groq
    Groq ====>|4. 결과 반환| API
    API -->|5. AES-256 암호화 저장| DB
    API -->|6. 보안 응답 반환| User

    subgraph "K8s Secure Cluster"
        Ingress
        API
        DB
    end

    style Groq fill:#f96,stroke:#333,stroke-width:2px
    style Ingress fill:#f95,stroke:#333
    style API fill:#dff,stroke:#333
    style DB fill:#eee,stroke:#333
```

---

## 🔐 보안 검증 결과 요약

| 테스트 항목 | 결과 |
|------------|------|
| SYN Flood DDoS 시뮬레이션 | ✅ 인프라 레벨 영향 실증 |
| JWT 만료 토큰 접근 | ✅ 인증 실패 (정상 차단) |
| JWT 잘못된 서명 토큰 접근 | ✅ 인증 실패 (정상 차단) |
| AES-256 로그 암호화 저장 | ✅ 확인 |
| Prometheus 메트릭 수집 | ✅ 확인 |
| Grafana 공격 구간 시각화 | ✅ 확인 |

---

## 📅 개발 진행 현황

| Phase | 내용 | 상태 |
|-------|------|------|
| Phase 1 | K8s 클러스터 구축 및 Nginx Ingress 설정 | ✅ 완료 |
| Phase 2 | FastAPI + Groq 연동 및 JWT 인증 구현 | ✅ 완료 |
| Phase 3 | AES-256 암호화 및 PostgreSQL 연동 | ✅ 완료 |
| Phase 4 | Prometheus + Grafana 모니터링 구축 | ✅ 완료 |
| Phase 5 | DDoS / JWT 보안 검증 테스트 | ✅ 완료 |