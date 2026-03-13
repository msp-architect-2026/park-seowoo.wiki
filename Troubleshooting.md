# 트러블슈팅 기록 (2026-03-10)

## 1. Rate Limiting 검증 중 503 응답 문제

### 문제 상황
Rate Limiting 테스트 스크립트를 실행했을 때
버스트 요청에서 429가 아닌 503 응답이 왔다.
테스트 결과는 "Rate Limit 발동 실패"로 판정됐다.

### 원인 분석
NGINX Ingress ConfigMap의 기본 설정을 확인해보니
limit-req-status-code와 limit-conn-status-code가
기본값인 503으로 설정되어 있었다.

### 해결 과정
kubectl edit으로 ConfigMap을 직접 수정했다.

limit-req-status-code: "429"
limit-conn-status-code: "429"

변경 후 NGINX Controller를 재시작했다.

kubectl rollout restart deployment ingress-nginx-controller -n ingress-nginx

재시작 후 테스트를 다시 실행하니 429로 정상 차단됐다.

### 배운 점
NGINX Ingress의 기본 Rate Limit 응답 코드가
429가 아닌 503이라는 걸 몰랐다.
ConfigMap 변경 후 반드시 Controller를 재시작해야
설정이 반영된다는 것도 직접 겪으면서 알게 됐다.

---

## 2. 로그인 없이 AI 서비스 접근 문제

### 문제 상황
ai.seowoo.local:32564 접속 시 로그인 페이지 없이
바로 AI 채팅 화면으로 넘어갔다.
인증이 전혀 없는 상태였다.

### 원인 분석
kubectl describe ingress secure-api-ingress로
확인해보니 Annotations에 인증 관련 설정이
전혀 없었다. 클러스터에 인증 서비스 자체가
없는 상태였다.

### 해결 과정
MariaDB를 활용한 JWT 인증 서비스를 직접 구축했다.

1. MariaDB chatdb에 users 테이블 생성
2. Flask 기반 auth-service 개발
   - /login: 로그인 페이지 및 JWT 토큰 발급
   - /validate: 토큰 유효성 검증
3. Docker 이미지 빌드 후 K8s 배포

---

## 3. 워커노드 이미지 전송 권한 문제

### 문제 상황
auth-service Docker 이미지를 워커노드에
전송하려 했으나 scp 명령 실행 시
Permission denied 오류가 발생했다.

### 원인 분석
워커노드의 .ssh 폴더 권한이
docker 그룹으로 설정되어 있었다.

ls -la 결과:
drwx------ 2 vboxuser docker 4096 .ssh

### 해결 과정
워커노드에서 .ssh 폴더 권한을 수정했다.

sudo chown -R vboxuser:vboxuser ~/.ssh
chmod 700 ~/.ssh

이후 방향을 바꿔서 워커노드에서
마스터노드 파일을 당겨오는 방식으로 전환했다.

scp vboxuser@192.168.10.242:/tmp/auth-service.tar ~/Downloads/

워커노드에서 containerd로 이미지를 로드했다.

sudo ctr -n k8s.io images import ~/Downloads/auth-service.tar

---

## 4. ErrImageNeverPull 오류

### 문제 상황
auth-service Pod 배포 시 ErrImageNeverPull 오류가
발생하며 Pod이 Running 상태가 되지 않았다.

### 원인 분석
마스터노드에서 빌드한 Docker 이미지가
워커노드에는 없는 상태였다.
imagePullPolicy: Never로 설정되어 있어서
워커노드에 이미지가 없으면 실행이 안 됐다.

### 해결 과정
위 3번 트러블슈팅과 연계하여
워커노드에 이미지를 직접 로드하여 해결했다.

---

## 5. 414 Request-URI Too Large 오류

### 문제 상황
Ingress에 auth-signin URL을 설정한 후
브라우저로 접속하니 414 오류가 발생했다.

### 원인 분석
auth-signin으로 리다이렉트 시
redirect 파라미터가 URL에 길게 붙으면서
NGINX의 기본 헤더 버퍼 크기를 초과했다.

### 해결 과정
ConfigMap에 버퍼 크기를 늘려줬다.

large-client-header-buffers: "4 32k"
client-header-buffer-size: "32k"

NGINX Controller 재시작 후 정상 접속됐다.

---

## 6. 무한 리다이렉션 루프

### 문제 상황
로그인 페이지(/login)로 접속하면
계속 리다이렉션이 반복되며 접속이 안 됐다.

### 원인 분석
/login 경로도 인증 검사 대상에 포함되어 있어서
로그인 페이지 접속 → 인증 없음 → /login으로 리다이렉트
→ 다시 인증 없음 → 무한 반복이 발생했다.

### 해결 과정
Ingress를 두 개로 분리했다.

auth-ingress: /login, /validate (인증 불필요)
secure-api-ingress: /, /ask (인증 필요)

기존 Ingress를 삭제하고 두 개로 나눠서 재적용했다.

kubectl delete ingress secure-api-ingress -n default
kubectl apply -f secure-api-ingress.yaml

---

## 7. MariaDB 호스트명 오류

### 문제 상황
로그인 시도 시 브라우저에
Unknown MySQL server host 'mariadb' 오류가 떴다.
AI 채팅 화면 대신 검은 배경에 에러 메시지만 나왔다.

### 원인 분석
auth-service의 DB_HOST 환경변수를 mariadb로
설정했으나 실제 K8s 서비스명이 달랐다.

kubectl get svc -n default 결과
mariadb-service 로 확인됐다.

### 해결 과정
auth-service.yaml의 DB_HOST 환경변수를
mariadb-service로 수정 후 재배포했다.

kubectl apply -f auth-service.yaml
kubectl rollout restart deployment auth-service -n default

재시작 후 로그인이 정상적으로 동작했다.

---

## 8. JWT 토큰 미포함 접근 차단 확인

### 문제 상황
인증 토큰 없이 /ask 엔드포인트에 접근을 시도했다.

### 원인 분석
JWT 토큰이 없는 요청은 보안 게이트웨이 단계에서
즉각 차단되며 에러 메시지를 반환했다.

### 해결 과정
정상적인 로그인을 통해 JWT 토큰을 발급받은 후
요청 헤더에 토큰을 포함하여 재시도하니 정상 응답됐다.

### 배운 점
인증 토큰 없이는 API 접근 자체가 불가능하다는 것을
실제로 확인했다.

---

## 9. AES-256 암호화 키 불일치 문제

### 문제 상황
서버와 클라이언트 간 통신 중
Padding is incorrect 에러가 발생했다.

### 원인 분석
API 키를 갱신하는 과정에서 K8s Secret의
ENCRYPTION_KEY를 이전 값으로 덮어씌웠다.
서버와 클라이언트의 암호화 키가 달라지면서
복호화가 실패했다.

### 해결 과정
클라이언트의 키와 K8s Secret의 ENCRYPTION_KEY를
32바이트로 정확히 일치시켜 복호화가 정상 동작했다.

kubectl edit secret api-secrets -n default

### 배운 점
대칭키 암호화는 서버와 클라이언트가 동일한 키를
사용해야 한다. K8s Secret을 수정할 때는
연관된 모든 곳의 키도 함께 확인해야 한다.

---

## 10. 코드 수정 후 이전 버전 Pod 유지 문제

### 문제 상황
코드를 수정하고 Docker 이미지를 새로 빌드했음에도
서버에서 계속 404 Not Found 에러가 발생했다.

### 원인 분석
deployment.yaml의 이미지 태그가 갱신되지 않아서
K8s가 기존 이미지를 그대로 사용하고 있었다.
이미지를 새로 빌드해도 태그가 같으면
K8s는 기존 Pod을 유지한다.

### 해결 과정
이미지 태그를 v5.0으로 올리고
기존 deployment를 삭제 후 재배포했다.

kubectl delete deployment secure-api -n default
kubectl apply -f deployment.yaml

### 배운 점
K8s에서 이미지를 업데이트할 때는 반드시
태그를 변경해야 새 이미지가 적용된다.
태그를 latest로 고정하면 이런 문제가 반복될 수 있다.

---

## 11. K8s Secret 환경변수 미주입으로 인한 401 오류

### 문제 상황
API 호출 시 Missing Authentication header 에러가
발생하며 401 응답이 왔다.

### 원인 분석
두 가지 가능성을 확인했다.
1. K8s Secret에 담긴 키가 Pod의 환경변수로
   전달되지 않는 경우
2. 코드에서 api_key 파라미터가 누락된 경우

### 해결 과정
원인 파악을 위해 API 키를 코드에 직접 하드코딩하여
인프라 설정 오류인지 코드 오류인지 확인했다.
직접 하드코딩 후 통신이 성공했기 때문에
K8s Secret 주입 설정에 문제가 있었음을 확인했다.

deployment.yaml에서 Secret 환경변수 주입 설정을
올바르게 수정한 후 하드코딩을 제거했다.

### 배운 점
디버깅 시 하드코딩으로 인프라 문제와 코드 문제를
분리해서 확인하는 방법이 효과적이었다.
단, 디버깅 후 반드시 하드코딩을 제거해야 한다.


## 12. K8s PersistentVolume 미설정으로 인한 DB 초기화 문제

### 문제 상황
VM을 껐다 켠 후 로그인 시 Table 'chatdb.users' doesn't exist 에러가 발생하며 서비스에 접근이 불가능했다.

### 원인 분석

1.MariaDB 파드가 재시작 되면서 데이터가 초기화된 경우
2.DB 자체가 내려간 경우

### 해결 과정
kubectl get pods 로 확인한 결과 파드가 재시작된 흔적(RESTARTS: 1)을 발견했다.
kubectl get pvc 결과 PersistentVolume이 없었음을 확인했다.
PV/PVC를 생성하고 mariadb-deployment.yaml에 volumeMounts를 추가하여 /var/lib/mysql 디렉토리를 영구 저장소에 마운트했다.
이후 테이블과 계정을 재생성하여 서비스를 복구했다.

### 배운 점
Kubernetes에서 DB를 운영할 때 PersistentVolume 설정이 없으면 파드 재시작 시 데이터가 모두 초기화된다.
VM 재시작, 파드 재스케줄링 등 예상치 못한 상황에서도 데이터가 유지되려면 반드시 PV/PVC 설정이 필요하다.


## 13. Calico Node CrashLoopBackOff - 권한 부족

### 문제 상황
Calico 설치 후 calico-node 파드가 CrashLoopBackOff 상태가 됐다. 로그를 확인하니 권한 관련 에러가 발생하고 있었다.
### 원인 분석
calico-node 서비스 계정에 클러스터 권한이 부여되지 않아 필요한 리소스에 접근하지 못했다.

### 해결 과정
clusterrolebinding을 생성해 cluster-admin 권한을 부여했다.
권한 부여 후 파드를 재시작하니 Running 상태로 전환됐다.

### 배운 점
Calico 같은 CNI 플러그인은 클러스터 전체 리소스에 접근해야 하기 때문에 서비스 계정에 충분한 권한이 필요하다. 설치 후 파드 로그를 먼저 확인하는 습관이 중요하다는 걸 알게 됐다.


## 14. BIRD 프로세스 충돌
### 문제 상황
VM 재시작 후 calico-node 파드가 다시 CrashLoopBackOff가 됐다. 로그에 I found another BIRD running 에러가 반복됐다.
### 원인 분석
VM을 껐다 켜는 과정에서 이전 Calico 프로세스가 완전히 종료되지 않고 잔존해 있었다. 새로 뜨는 파드와 충돌이 발생했다.
### 해결 과정
잔존 프로세스를 직접 종료한 후 파드를 재시작했다.

### 배운 점
VM 재시작 후 네트워크 플러그인 관련 프로세스가 제대로 정리되지 않을 수 있다. 이런 경우 로그에서 직접 원인을 찾아 프로세스를 수동으로 정리해야 한다는 걸 알게 됐다.


## 15. calico-kube-controllers 권한 부족
### 문제 상황
calico-node는 Running이 됐지만 calico-kube-controllers가 계속 CrashLoopBackOff 상태였다. 로그에 clusterinformations is forbidden 에러가 발생했다.
### 원인 분석
calico-node 권한만 부여했고 calico-kube-controllers 서비스 계정에는 권한을 부여하지 않았다.
### 해결 과정
calico-kube-controllers 서비스 계정에도 동일하게 권한을 부여했다.

### 배운 점
Calico는 calico-node와 calico-kube-controllers 두 컴포넌트가 각각 별도의 서비스 계정을 사용한다. 두 계정 모두 권한을 확인해야 한다는 걸 알게 됐다.


## 16. GitLab Runner Docker 권한 문제
### 문제 상황
GitLab CI/CD 파이프라인 build 스테이지에서 docker build 명령이 실패했다. permission denied 에러가 발생했다.
### 원인 분석
gitlab-runner 유저가 docker 그룹에 포함되지 않아 Docker 소켓에 접근하지 못했다.
### 해결 과정
gitlab-runner 유저를 docker 그룹에 추가했다.
bashsudo usermod -aG docker gitlab-runner
### 배운 점
Runner가 Docker를 사용하려면 해당 유저가 반드시 docker 그룹에 포함되어 있어야 한다. 권한 변경 후에는 Runner를 재시작해야 적용된다는 것도 알게 됐다.


## 17. kubectl 접근 권한 문제
### 문제 상황
deploy 스테이지에서 kubectl apply 명령이 실패했다. gitlab-runner 유저로 실행 시 kubeconfig를 찾지 못했다.
### 원인 분석
kubeconfig 파일이 root 유저 홈 디렉토리에만 있었고 gitlab-runner 유저는 접근할 수 없었다.
### 해결 과정
kubeconfig를 gitlab-runner 홈 디렉토리에 복사했다.

bash
sudo cp ~/.kube/config /home/gitlab-runner/.kube/config
sudo chown gitlab-runner /home/gitlab-runner/.kube/config

### 배운 점
CI/CD Runner가 kubectl을 사용하려면 Runner 유저 기준으로 kubeconfig 경로와 권한을 별도로 설정해야 한다는 걸 알게 됐다.


## 18. ArgoCD k8s 폴더 인식 문제
### 문제 상황
ArgoCD App 생성 후 GitLab 저장소의 yaml 파일을 인식하지 못했다. Sync 시도 시 리소스가 비어있었다.
### 원인 분석
yaml 파일들이 루트 폴더와 여러 하위 폴더에 혼재되어 있어 ArgoCD가 경로를 제대로 인식하지 못했다.
### 해결 과정
배포에 필요한 yaml 파일만 k8s/ 폴더로 분리했다.
bashmkdir k8s
cp secure-api/*.yaml k8s/
git add . && git commit -m "Add k8s manifests folder" && git push
ArgoCD App의 Path를 k8s로 설정하니 정상 인식됐다.
### 배운 점
ArgoCD는 지정한 경로의 yaml 파일만 인식한다. 배포용 manifest 파일은 별도 폴더로 분리해서 관리하는 게 좋다는 걸 알게 됐다.

## 19.Nginx 메트릭 이름 불일치 문제
### 문제 상황
Grafana Alert Rule 생성 시 nginx_ingress_controller_requests 메트릭을 사용했으나 데이터가 수집되지 않았다.
### 원인 분석
Nginx Ingress Controller의 메트릭 이름이 달랐다.
### 해결 과정
Pod 내부에서 직접 메트릭 이름을 확인했다.
실제 메트릭 이름이 nginx_ingress_controller_nginx_process_requests_total임을 확인 후 수정하니 정상 수집됐다.
### 배운 점
메트릭 이름은 문서보다 Pod 내부에서 직접 확인하는게 정확하다.

## 20.Grafana Alert Rules 재시작 시 초기화 문제
### 문제 상황
Grafana Pod 재시작 후 생성했던 Alert Rules 8개가 전부 사라졌다.
### 원인 분석
Grafana의 설정 데이터가 Pod 내부에만 저장되어 재시작 시 초기화됐다.
### 해결 과정
Grafana DB를 직접 백업하는 방법으로 대응했다.
### 배운 점
Self-signed 인증서 적용 시 HSTS 문제를 미리 고려해야 한다. TLS 적용은 서비스 전체 흐름을 파악한 후 단계적으로 진행해야 한다.




---
[◀ Previous](API-Specification) | [Archive](Home) | [Next ▶](프로젝트-이행-및-완료-보고서)