# 📊 중간 점검 (Mid-term Review)

> 중간 점검 일시: 2026년 3월 8일

---

## 1. 중간 점검 시점 완료 항목

| 항목 | 완료 여부 | 비고 |
|------|-----------|------|
| Kubernetes 클러스터 구축 | ✅ 완료 | vm-master + vm-worker |
| Calico Network Policy | ✅ 완료 | Pod 간 통신 제어 |
| JWT 인증 + Rate Limiting | ✅ 완료 | Nginx Ingress 적용 |
| AES-256 암호화 저장 | ✅ 완료 | MariaDB 저장 확인 |
| Prometheus + Grafana | ✅ 완료 | 모니터링 대시보드 구성 |
| GitLab CI/CD 파이프라인 | ✅ 완료 | Pipeline Passed 확인 |
| ArgoCD GitOps 배포 | ✅ 완료 | Synced 확인 |
| DDoS 공격 시뮬레이션 | ✅ 완료 | Attacker VM 활용 |
| Slack 알림 연동 | ❌ 미완료 | 추후 구현 예정 |

---

## 2. 중간 점검 시점 진행률

| 항목 | 완료율 |
|------|--------|
| 인프라 구축 | 100% |
| 보안 기능 | 100% |
| 모니터링 | 80% (Slack 알림 미완) |
| CI/CD | 100% |
| 문서화 | 30% |
| **전체** | **약 80%** |

---

## 3. 데모 시연 영상 및 argo cd 인프라구성 및 GitLab 파이프라인

### 공격 노드 VM 공격 장면 및 로그
> 중간 점검 시점 DDoS 공격 시뮬레이션 시연
> (Slack 알림 기능은 미완성 상태였으며 이후 추가 구현 완료)

공격노드로 마스터 노드 공격하는 영상
https://drive.google.com/file/d/1wIEI_mIr-ha7WQmYNxGUlpk7hlpbU-eU/view?usp=drive_link

공격노드에게 공격받고 로그 수집하는 영
https://drive.google.com/file/d/1rEa6DP2B_JdAQ6CEUjjUkp3N-nWWnNsK/view?usp=drive_link

### Argo CD 인프라 구성

<img width="1650" height="409" alt="{19234EDB-B188-41F4-A2F0-68037E2CE2ED}" src="https://github.com/user-attachments/assets/8b772645-204b-44a0-964e-f5282332e9a9" />



### GitLab 파이프라인

<img width="918" height="805" alt="{C87EA981-B3B7-4C57-84B6-4F1E37CED60A}" src="https://github.com/user-attachments/assets/e72a89e6-a4eb-4567-912e-b8a845ff2580" />


---

## 4. 잔여 작업 재산정

| 잔여 작업 | 우선순위 |
|-----------|---------|
| Slack 알림 연동 | 🔴 높음 |
| Wiki 기술 문서 작성 | 🔴 높음 |
| 최종 통합 테스트 보고서 | 🔴 높음 |
| Helm Chart 적용 | 🟡 중간 |

---

## 5. 방향 재조정 사항

- Slack 알림 기능 추가 구현 진행
- 문서화 작업 집중 필요
- Helm Chart는 시간 관계상 부분 적용으로 범위 축소
- 최종 마감(3월 12일)까지 Wiki 문서 완성 목표



---
[◀ Previous](CI-CD-Pipeline) | [Archive](Home) | [Next ▶](Technical-Docs)