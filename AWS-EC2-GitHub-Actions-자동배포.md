# AWS EC2와 GitHub Actions 자동배포

## 1. 작업 목적

`main` 브랜치에 코드가 병합되면 Spring Boot JAR를 자동으로 빌드하고 EC2에 배포합니다.

SSH 개인키나 장기 AWS Access Key를 GitHub에 저장하지 않는 구조를 사용합니다.

```text
GitHub main
  → GitHub Actions
  → OIDC 임시 AWS 권한
  → S3 JAR 업로드
  → SSM 원격 명령
  → EC2 deploy.sh
  → systemd 재시작
  → Nginx 서비스
```

## 2. 적용 환경

| 항목 | 값 |
|---|---|
| EC2 OS | Amazon Linux 2023 |
| 인스턴스 유형 | t3.micro |
| Java | Amazon Corretto 21 |
| 애플리케이션 | Spring Boot 4.0.7 JAR |
| 실행 계정 | `amtapp` |
| 설치 경로 | `/opt/all-my-trips` |
| 서비스 이름 | `all-my-trips.service` |
| 웹 서버 | Nginx |
| AWS 리전 | `ap-northeast-2` |

실제 계정 번호, 인스턴스 ID, S3 버킷, 역할 ARN은 AWS 콘솔에서 확인합니다.

## 3. 구성 요소를 사용한 이유

| 구성 요소 | 역할 | 사용 이유 |
|---|---|---|
| GitHub Environment `production` | 운영 배포값 관리 | 개발과 운영 배포 경계 분리 |
| GitHub OIDC | AWS 임시 자격 증명 | 장기 Access Key 저장 방지 |
| S3 | 배포 JAR 전달 | GitHub와 EC2 사이의 안정적인 파일 전달 |
| Systems Manager | EC2 원격 명령 | GitHub에 SSH Private Key 저장 불필요 |
| systemd | Spring Boot 프로세스 관리 | 재시작·자동 시작·로그 관리 |
| Nginx | 80/443 요청을 8080으로 전달 | Spring Boot 직접 노출 방지 |

## 4. EC2 준비

Java와 AWS CLI를 확인합니다.

```bash
java -version
aws --version
```

Java 21이 없다면 설치합니다.

```bash
sudo dnf install -y java-21-amazon-corretto-headless
```

전용 실행 계정과 폴더를 만듭니다.

```bash
sudo useradd --system \
  --home-dir /opt/all-my-trips \
  --shell /sbin/nologin \
  amtapp

sudo mkdir -p /opt/all-my-trips/releases
sudo mkdir -p /opt/all-my-trips/shared
sudo chown -R amtapp:amtapp /opt/all-my-trips
sudo chmod 750 /opt/all-my-trips
```

## 5. EC2 IAM 역할

EC2 역할에는 다음 권한이 필요합니다.

- `AmazonSSMManagedInstanceCore`
- 배포 S3 버킷 `releases/*`에 대한 `s3:GetObject`

확인 명령:

```bash
aws sts get-caller-identity
```

EC2 콘솔의 `연결 → 세션 관리자` 버튼이 활성화되어야 합니다.

## 6. 환경 파일과 systemd

환경 파일 경로:

```text
/opt/all-my-trips/shared/app.env
```

기본 예시:

```dotenv
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080
SERVER_ADDRESS=127.0.0.1
```

권한:

```bash
sudo chown root:amtapp /opt/all-my-trips/shared/app.env
sudo chmod 640 /opt/all-my-trips/shared/app.env
```

systemd 핵심 설정:

```ini
[Service]
Type=simple
User=amtapp
Group=amtapp
WorkingDirectory=/opt/all-my-trips
EnvironmentFile=/opt/all-my-trips/shared/app.env
ExecStart=/usr/bin/java -Xms128m -Xmx512m -jar /opt/all-my-trips/current.jar
SuccessExitStatus=143
Restart=on-failure
RestartSec=10
```

적용:

```bash
sudo systemctl daemon-reload
sudo systemctl enable all-my-trips
```

첫 JAR가 배포되기 전에는 서비스 시작 실패가 정상일 수 있습니다.

## 7. GitHub OIDC와 production 환경

AWS IAM에 GitHub OIDC 공급자를 등록합니다.

```text
Provider URL: https://token.actions.githubusercontent.com
Audience: sts.amazonaws.com
```

배포 역할의 신뢰 관계는 다음 범위로 제한합니다.

- 저장소: `heopath/TravelGuide-Project-Team1`
- 환경: `production`

GitHub 저장소에서 다음을 설정합니다.

```text
Settings
  → Environments
  → production
  → Deployment branches and tags
  → Selected branches and tags
  → main
```

Environment variables:

```text
AWS_REGION=ap-northeast-2
AWS_ROLE_ARN=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<GITHUB_DEPLOY_ROLE>
AWS_S3_BUCKET=<DEPLOY_BUCKET>
AWS_EC2_INSTANCE_ID=<EC2_INSTANCE_ID>
```

이 값들은 비밀번호는 아니지만 공개 문서에서는 마스킹합니다.

## 8. 자동배포 동작

권장 실행 조건:

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:
```

배포 작업은 다음 순서로 실행됩니다.

1. 저장소 체크아웃
2. Java 21 설정
3. Gradle 빌드와 테스트
4. 실행 JAR 업로드
5. OIDC로 AWS 역할 획득
6. S3 `releases/`에 JAR 업로드
7. SSM으로 EC2의 `deploy.sh` 실행
8. systemd 재시작
9. 헬스 체크

| 상황 | 자동배포 |
|---|---|
| 기능 브랜치 push | 실행 안 함 |
| Pull Request 생성 | 실행 안 함 |
| PR을 main에 merge | 실행 |
| main 직접 push | 실행 |
| Actions의 Run workflow | 수동 재배포 |
| 빌드 또는 테스트 실패 | 배포하지 않음 |

## 9. Nginx 연결

Nginx는 외부 요청을 내부 Spring Boot로 전달합니다.

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

검증:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -I http://127.0.0.1/home
```

## 10. 운영 명령

```bash
sudo systemctl status all-my-trips --no-pager
sudo journalctl -u all-my-trips -n 100 --no-pager
sudo journalctl -u all-my-trips -f
sudo systemctl status nginx --no-pager
sudo nginx -t
sudo ss -lntp | grep -E ':80|:443|:8080'
```

## 11. 자주 발생한 오류

| 증상 | 원인 | 해결 |
|---|---|---|
| `chmod: gradlew: No such file` | 워크플로의 프로젝트 경로 오류 | 실제 `gradlew` 위치에 맞게 `working-directory` 수정 |
| 브라우저 timeout | 보안 그룹 80/443 또는 공인 IP 문제 | 현재 보안 그룹과 IP 확인 |
| 서비스가 시작되지 않음 | `current.jar` 없음 또는 환경값 오류 | 배포 JAR·systemd 로그 확인 |
| GitHub OIDC 실패 | 신뢰 관계의 저장소·환경 불일치 | IAM trust policy와 production 환경 확인 |
| SSM 명령 실패 | EC2 IAM 역할 또는 Agent 문제 | `AmazonSSMManagedInstanceCore`와 인스턴스 역할 확인 |

## 12. 완료 기준

- [ ] EC2에서 Java 21과 AWS CLI 확인
- [ ] Session Manager 연결 성공
- [ ] `amtapp`과 `/opt/all-my-trips` 구성
- [ ] `app.env` 권한 `640`
- [ ] systemd 서비스 활성화
- [ ] GitHub OIDC 배포 역할 구성
- [ ] production 환경을 main으로 제한
- [ ] main 병합 후 Actions 성공
- [ ] Spring Boot와 Nginx가 active
- [ ] `/home` 응답 확인

