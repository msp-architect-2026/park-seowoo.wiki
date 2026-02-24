# 🛡️ Secure AI Gateway System
> **Kubernetes 기반 트래픽 제어 및 Groq Cloud API 데이터 보호 아키텍처**

![K8s](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-f55036?style=for-the-badge&logo=fastapi&logoColor=white)
![Security](https://img.shields.io/badge/AES--256-Encrypted-green?style=for-the-badge&logo=linux)

---

## 🎯 프로젝트 기획 의도
본 프로젝트는 초고속 AI 추론 엔진인 **Groq Cloud API**를 활용할 때 발생할 수 있는 **보안 취약점(DDoS 공격, 데이터 유출 등)**을 인프라 레벨에서 원천 차단하기 위해 기획되었습니다. 단순한 기능 구현을 넘어, 엔터프라이즈급 보안 인프라 구성을 목표로 합니다.

## 🚀 핵심 보안 메커니즘
1. **지능형 트래픽 제어**: Nginx Ingress의 Rate Limit 설정을 통한 DDoS 방어.
2. **제로 트러스트 네트워크**: Calico CNI Network Policy를 활용한 DB 파드 물리적 격리.
3. **데이터 기밀성 보장**: Fernet(AES-256) 알고리즘을 이용한 로그 데이터 암호화 저장.

---

## 🗺️ 전체 시스템 흐름도 (Mermaid)

```mermaid

graph TD
    %% 노드 정의
    User((사용자))
    Ingress{Nginx Ingress}
    API[FastAPI Gateway]
    Auth[JWT / Secret]
    Groq[[Groq Cloud API]]
    DB[(PostgreSQL)]

    %% 흐름 정의
    User -->|HTTPS 요청| Ingress
    Ingress -->|1. Rate Limit 체크| API
    
    API -.->|2. 신원 검증| Auth
    Auth -.-> API

    %% 경로를 우측으로 넓게 배치하여 텍스트 겹침 방지
    API ====>|3. 초고속 추론 요청| Groq
    Groq ====>|4. 결과 반환| API
    
    API -->|5. AES-256 암호화 저장| DB
    API -->|6. 보안 응답 반환| User

    %% 스타일 및 그룹화
    subgraph "K8s Secure Cluster"
        Ingress
        API
        DB
    end

    %% 시각적 강조 스타일링
    style Groq fill:#f96,stroke:#333,stroke-width:2px
    style Ingress fill:#f95,stroke:#333
    style API fill:#dff,stroke:#333
    style DB fill:#eee,stroke:#333