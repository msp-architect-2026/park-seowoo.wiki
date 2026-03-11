# 🔒 TLS/SSL

> OpenSSL Self-signed 인증서를 생성하고
> Kubernetes Secret으로 등록하여
> Nginx Ingress Controller에 HTTPS를 적용한 구성을 기록한다.

---

## 1. 개요

HTTP는 데이터를 평문으로 전송하기 때문에
네트워크 구간에서 데이터가 도청되거나 변조될 수 있다.

TLS를 Ingress 레벨에서 적용하면 클라이언트와 서버 간
모든 통신이 암호화되어 데이터 기밀성과 무결성을 보장할 수 있다.

본 프로젝트에서는 외부 CA 없이 OpenSSL로 Self-signed 인증서를 생성하여
Kubernetes 클러스터 내부에서 HTTPS를 구성했다.

---

## 2. 동작 원리

### TLS Handshake 흐름

\```
클라이언트
    ↓ HTTPS 요청 (NodePort 32548 → 443)
Nginx Ingress Controller
    ↓ TLS Handshake 시작
    ↓ 서버 인증서 전송 (tls-secret)
    ↓ 세션 키 협상 (TLS_AES_256_GCM_SHA384)
    ↓ 암호화 통신 시작
백엔드 서비스 (HTTP)
\```

### 포트 구조

| 구분 | 포트 | 설명 |
|------|------|------|
| NodePort (HTTPS) | 32548 | 외부에서 접근하는 HTTPS 포트 |
| NodePort (HTTP) | 32564 | 외부에서 접근하는 HTTP 포트 |
| Ingress HTTPS | 443 | Nginx Ingress 내부 HTTPS 포트 |
| Ingress HTTP | 80 | Nginx Ingress 내부 HTTP 포트 |

### Self-signed vs CA 인증서

| 구분 | Self-signed | CA 인증서 |
|------|------------|---------|
| 발급 비용 | 무료 | 유료 (Let's Encrypt는 무료) |
| 브라우저 신뢰 | 경고 발생 | 자동 신뢰 |
| 적합한 환경 | 개발/테스트 | 운영 환경 |
| 발급 방법 | OpenSSL | CA 기관 또는 Cert-Manager |

---

## 3. 인증서 생성

OpenSSL로 RSA 2048비트 Self-signed 인증서를 생성했다.

\```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=ai.seowoo.local"
\```

| 옵션 | 설명 |
|------|------|
| `-x509` | Self-signed 인증서 형식으로 생성 |
| `-nodes` | 개인키를 암호화하지 않고 생성 |
| `-days 365` | 인증서 유효기간 365일 |
| `-newkey rsa:2048` | RSA 2048비트 키쌍 생성 |
| `-subj "/CN=ai.seowoo.local"` | Common Name을 도메인으로 지정 |

### 인증서 정보 확인

\```bash
openssl x509 -in ~/secure-api-project/tls.crt -text -noout \
  | grep -E "Subject|Issuer|Not Before|Not After"
\```

<img width="953" height="148" alt="{797BC8A0-BCF9-49F3-830C-868ED36B065B}" src="https://github.com/user-attachments/assets/874087b3-258d-403e-b59b-02294b49458d" />

| 항목 | 값 |
|------|------|
| Issuer | CN = ai.seowoo.local |
| Subject | CN = ai.seowoo.local |
| Not Before | Mar 10 06:12:22 2026 GMT |
| Not After | Mar 10 06:12:22 2027 GMT |

---

## 4. Kubernetes Secret 등록

생성한 인증서와 개인키를 Kubernetes TLS Secret으로 등록했다.
Nginx Ingress Controller는 이 Secret에서 인증서를 읽어 TLS를 처리한다.

\```bash
kubectl create secret tls tls-secret \
  --cert=/home/vboxuser/secure-api-project/tls.crt \
  --key=/home/vboxuser/secure-api-project/tls.key \
  -n default
\```

### Secret 확인

\```bash
kubectl get secret tls-secret -n default
\```

<img width="525" height="69" alt="{CFB146EF-FD7D-4655-8E55-CB5A3D3161F8}" src="https://github.com/user-attachments/assets/b3116492-c01f-4495-9b16-d3b327043752" />

- `kubernetes.io/tls` 타입으로 정상 등록 확인
- `DATA: 2` → tls.crt, tls.key 2개 파일 포함

---

## 5. Ingress TLS 설정

Ingress yaml에 `tls` 섹션을 추가하여 HTTPS를 활성화했다.
`secretName`에 등록한 Secret 이름을 지정하면
Nginx Ingress Controller가 자동으로 인증서를 로드한다.

\```yaml
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - ai.seowoo.local
      secretName: tls-secret
\```

### Ingress 포트 확인

\```bash
kubectl get ingress -n default
\```

<img width="654" height="90" alt="{C6ABC022-CE54-458A-8AD0-26C18DC4BD46}" src="https://github.com/user-attachments/assets/2f3a7b17-2928-40d9-91ee-b01e4630fddd" />

- `80, 443` 포트 정상 활성화 확인

---

## 6. HTTPS 접속 확인

\```bash
curl -k https://ai.seowoo.local:32548 -v 2>&1 \
  | grep -E "SSL|TLS|certificate|HTTP/"
\```

<img width="949" height="633" alt="{86B37EBE-D349-4D21-907F-4F5C1C9CFF6D}" src="https://github.com/user-attachments/assets/459603a0-4361-4663-adcf-18d79cc52c43" />


- `SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384` 확인
- `self-signed certificate (18), continuing anyway` 확인
- `HTTP/2 302` 정상 응답 확인

### 브라우저 접속 시 경고 처리

Self-signed 인증서는 공인 CA에서 발급한 인증서가 아니기 때문에
브라우저에서 보안 경고가 발생한다.

\```
"연결이 안전하지 않습니다" 경고 발생
→ 고급 → 안전하지 않음으로 이동 클릭
→ 정상 접속
\```

운영 환경에서는 Cert-Manager + Let's Encrypt를 활용하여
공인 인증서를 자동 발급받는 것을 권장한다.

---

## 7. 관련 파일

- `k8s/secure-api-ingress.yaml`
- `tls.crt`
- `tls.key`





























