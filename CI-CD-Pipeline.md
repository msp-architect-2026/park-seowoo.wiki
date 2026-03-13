# CI/CD Pipeline

> GitLab CI/CD 파이프라인을 구축하고 ArgoCD와 연동하여
> 코드 push 시 Kubernetes에 자동 배포되는
> GitOps 기반 배포 시스템 구축 과정을 기록한다.

---

## 1. 파이프라인 구성

### 적용 설정

| 항목 | 내용 |
|------|------|
| CI/CD 도구 | GitLab CE (Docker 설치) |
| Runner | GitLab Runner shell executor (vm-master) |
| 파이프라인 스테이지 | build → deploy |
| GitOps 도구 | ArgoCD v3.3.2 |
| 감지 경로 | GitLab 저장소 `k8s` 폴더 |

### 배포 흐름
```
개발자 코드 push
    ↓
GitLab CI/CD 파이프라인 자동 실행
    ↓
build 스테이지 (빌드/테스트)
    ↓
deploy 스테이지 (이미지 배포)
    ↓
ArgoCD k8s 폴더 변경사항 감지
    ↓
Kubernetes 자동 동기화 및 배포
```

---

## 2. GitLab CI/CD 파이프라인 확인

> `GitLab CI/CD → Pipelines`

![GitLab Pipeline](https://github.com/user-attachments/assets/852c5e8e-7e8d-471c-97c1-923581af6263)

- build, deploy 스테이지 전부 Passed 확인
- 코드 push 시 자동으로 파이프라인 실행 확인

---

## 3. ArgoCD 자동 배포 확인

> `http://192.168.10.242:32254`

![ArgoCD 인프라 구조](https://github.com/user-attachments/assets/0cf5d0d0-70ab-441c-987a-251c8dfa714e)

- Healthy / Synced 상태 확인
- GitLab master 브랜치 변경사항 자동 감지 확인
- Kubernetes 리소스 자동 동기화 확인

---

## 4. 자동 배포 테스트 결과

| # | 테스트 항목 | 결과 |
|---|----------|------|
| 1 | 코드 push → 파이프라인 자동 실행 | 정상 동작 |
| 2 | build 스테이지 성공 | Passed |
| 3 | deploy 스테이지 성공 | Passed |
| 4 | ArgoCD 변경사항 감지 | Synced |
| 5 | Kubernetes 자동 배포 | Healthy |

---

## 5. 회고

GitLab Runner를 shell executor로 설정하여
vm-master에서 직접 빌드 및 배포 명령어가 실행되도록 구성했다.

ArgoCD가 GitLab 저장소의 `k8s` 폴더를 감지하여
변경사항 발생 시 Kubernetes 리소스를 자동으로 동기화한다.

코드 push → 자동 빌드 → 자동 배포 전체 흐름이
정상적으로 동작함을 검증했으며 5/5 테스트 전부 통과했다.

---

## 6. 관련 파일

- `.gitlab-ci.yml`
- `k8s/*.yaml`



---
[◀ Previous](Monitoring-Strategy) | [Archive](Home) | [Next ▶](Mid-term-Review)