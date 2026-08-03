# 회원가입 개발 환경과 EC2 운영 배포

> 이 문서는 회원가입 기능을 만들 때 로컬 PC에서 RDS를 연결한 과정과, 완성된 기능을 EC2 운영 서버에서 실행하도록 설정한 이유를 한 번에 설명합니다.

## 1. 먼저 전체 흐름 이해하기

```text
[로컬 개발]
팀원 PC의 Spring Boot
  -> SSH 터널(EC2 경유)
  -> 비공개 PostgreSQL RDS
  -> 회원가입 데이터 확인

[운영 배포]
feature -> develop -> main 병합
  -> GitHub Actions 빌드
  -> S3에 JAR 전달
  -> SSM으로 EC2 배포
  -> systemd가 Spring Boot 재시작
  -> Nginx와 Cloudflare를 거쳐 사용자에게 서비스
```

로컬 개발과 운영 서버가 같은 RDS를 사용하면 회원가입 API가 실제 테이블에 데이터를 저장하는지 확인할 수 있습니다. 하지만 RDS는 인터넷에 공개하지 않았기 때문에 팀원 PC가 바로 접속할 수 없습니다. 따라서 EC2를 안전한 중간 통로로 사용하는 SSH 터널이 필요합니다.

운영에서는 개발자의 PC를 거치지 않습니다. EC2와 RDS가 같은 VPC 안에서 직접 통신하고, DB 접속 정보는 EC2의 환경 파일에서 읽습니다.

## 2. 각 구성 요소를 사용한 이유

| 구성 요소 | 하는 일 | 사용한 이유 |
|---|---|---|
| RDS PostgreSQL | 회원과 여행 데이터를 저장 | 팀이 같은 DB를 사용하고 백업·운영을 쉽게 관리 |
| EC2 | Spring Boot JAR 실행 | 실제 사용자가 접속하는 서버 |
| SSH 터널 | 팀원 PC의 요청을 EC2 경유로 RDS에 전달 | RDS 5432 포트를 인터넷에 공개하지 않음 |
| `local` 프로필 | 로컬 개발 설정 선택 | 운영 설정과 개발 설정을 분리 |
| `prod` 프로필 | EC2 운영 설정 선택 | 운영 DB, 보안 쿠키, 캐시 설정을 분리 |
| `app.env` | 운영 DB 주소·계정·비밀번호 보관 | 비밀값을 GitHub 소스코드에 올리지 않음 |
| systemd | Spring Boot 실행·재시작 | 장애 시 재시작하고 서버 재부팅 후 자동 실행 |
| Nginx | 80/443 요청을 내부 8080으로 전달 | Spring Boot를 직접 노출하지 않고 HTTPS 연결 |
| GitHub Actions | main 병합 시 빌드·배포 | 수동 파일 복사 실수를 줄이고 동일한 방식으로 배포 |

## 3. 로컬에서 RDS 연결하기

### 3.1 먼저 확인할 것

- EC2와 RDS가 `실행 중`이어야 합니다.
- EC2 보안 그룹의 SSH 22 포트는 작업자의 현재 IP만 허용합니다.
- RDS 보안 그룹의 5432 소스는 EC2 보안 그룹으로 제한합니다.
- PEM 파일, DB 계정과 비밀번호는 팀장에게 안전한 방법으로 전달받습니다.

### 3.2 SSH 터널 실행

별도의 CMD 창에서 다음 명령을 실행하고 창을 닫지 않습니다.

```powershell
ssh -i "C:\path\amt-prod-key.pem" -N `
  -L 15432:<RDS_ENDPOINT>:5432 `
  ec2-user@<EC2_ELASTIC_IP>
```

의미는 다음과 같습니다.

- `15432`: 내 PC에서 사용할 임시 포트
- `<RDS_ENDPOINT>:5432`: 실제 PostgreSQL 목적지
- `ec2-user@<EC2_ELASTIC_IP>`: RDS까지 연결해 주는 중간 EC2 서버
- `-N`: 원격 명령은 실행하지 않고 터널만 유지

터널 확인:

```powershell
netstat -ano | findstr :15432
```

`LISTENING`이 보이면 준비된 것입니다.

### 3.3 Spring Boot 실행 환경값

IntelliJ의 실행 설정에서 `local` 프로필과 환경변수를 함께 설정합니다.

```text
SPRING_PROFILES_ACTIVE=local
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:15432/all_my_trip?sslmode=require
SPRING_DATASOURCE_USERNAME=<DB_USER>
SPRING_DATASOURCE_PASSWORD=<DB_PASSWORD>
SPRING_FLYWAY_ENABLED=false
```

프로필만 `local`로 선택하고 DB 환경변수를 넣지 않으면 다른 로컬 DB 주소를 읽을 수 있습니다. 반드시 실행 로그에서 실제 JDBC 주소와 활성 프로필을 확인합니다.

CMD에서 실행할 때는 환경변수와 Spring Boot가 같은 창에서 실행되어야 합니다.

```powershell
set SPRING_PROFILES_ACTIVE=local
set SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:15432/all_my_trip?sslmode=require
set SPRING_DATASOURCE_USERNAME=<DB_USER>
set SPRING_DATASOURCE_PASSWORD=<DB_PASSWORD>
set SPRING_FLYWAY_ENABLED=false
gradlew.bat bootRun
```

`Started ...Application`이 나오면 실행 완료입니다. `80% EXECUTING` 또는 `:bootRun`이 계속 보이는 것은 서버가 요청을 기다리는 정상 상태입니다.

## 4. 회원가입 기능 검증

서버가 실행 중인 상태에서 새 CMD를 열고 확인합니다.

```powershell
curl.exe -i "http://localhost:8080/api/v1/test"
```

회원가입 요청:

```powershell
curl.exe -i -X POST "http://localhost:8080/api/v1/auth/signup" `
  -H "Content-Type: application/json" `
  -d "{\"email\":\"test01@example.com\",\"password\":\"Password123!\",\"nickname\":\"traveler01\"}"
```

정상 기준:

- HTTP `201 Created`
- 공통 응답의 `success`가 `true`
- 응답에 `userId`, `email`, `nickname`, `role`, `status`가 포함
- 비밀번호 원문이나 해시가 응답에 포함되지 않음

DBeaver에서 확인:

```sql
SELECT user_id, email, nickname, role, status, created_at
FROM public.users
WHERE email = 'test01@example.com';
```

같은 이메일로 다시 요청했을 때 HTTP `409`와 `EMAIL_DUPLICATED`가 나오면 중복 검사도 정상입니다.

## 5. EC2 운영 환경으로 전환한 이유

로컬에서 성공한 것만으로는 실제 서비스가 된 것이 아닙니다. 팀원의 PC가 꺼지면 서비스도 꺼지고, 로컬 주소는 외부 사용자가 접속할 수 없습니다.

따라서 운영에서는 다음 구조로 바꿉니다.

```text
사용자 -> Cloudflare HTTPS -> Nginx -> 127.0.0.1:8080 Spring Boot -> RDS
```

EC2와 RDS는 같은 VPC에서 통신하므로 SSH 터널이 필요하지 않습니다. Spring Boot는 `prod` 프로필과 EC2의 `app.env`를 사용합니다.

## 6. EC2 운영 환경 파일 설정

환경 파일 위치:

```text
/opt/all-my-trips/shared/app.env
```

수정하기 전에 백업합니다.

```bash
sudo cp -a /opt/all-my-trips/shared/app.env \
  /opt/all-my-trips/shared/app.env.backup-YYYYMMDD
```

편집:

```bash
sudo vi /opt/all-my-trips/shared/app.env
```

입력 형식:

```text
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080
SERVER_ADDRESS=127.0.0.1

SPRING_DATASOURCE_URL=jdbc:postgresql://<RDS_ENDPOINT>:5432/all_my_trip?sslmode=require
SPRING_DATASOURCE_USERNAME=<APP_DB_USER>
SPRING_DATASOURCE_PASSWORD=<APP_DB_PASSWORD>

SPRING_FLYWAY_ENABLED=false
```

`SERVER_ADDRESS=127.0.0.1`은 8080 포트를 EC2 외부에 직접 노출하지 않고 Nginx만 접근하도록 제한하는 설정입니다.

권한 적용:

```bash
sudo chown root:amtapp /opt/all-my-trips/shared/app.env
sudo chmod 640 /opt/all-my-trips/shared/app.env
sudo -u amtapp test -r /opt/all-my-trips/shared/app.env && echo "app.env-readable"
```

의미:

- `root`만 환경 파일을 수정합니다.
- `amtapp`은 파일을 읽어서 Spring Boot를 실행할 수 있습니다.
- 다른 사용자는 DB 비밀번호를 읽을 수 없습니다.

비밀번호를 화면에 출력하지 않고 설정을 확인합니다.

```bash
sudo sed -E \
  's/^(SPRING_DATASOURCE_PASSWORD)=.*/\1=<hidden>/' \
  /opt/all-my-trips/shared/app.env
```

`sudo cat app.env`는 비밀번호가 터미널 기록이나 캡처에 남을 수 있으므로 사용하지 않습니다.

## 7. EC2에서 RDS와 서비스 확인

RDS 포트 연결:

```bash
nc -vz <RDS_ENDPOINT> 5432
```

`Connected`가 나오면 EC2에서 RDS까지 네트워크가 열린 것입니다. 이것은 로그인 성공이 아니라 포트 연결 성공이므로, 애플리케이션 로그의 Hikari 연결도 확인해야 합니다.

환경 파일을 직접 변경했다면 서비스를 재시작합니다.

```bash
sudo systemctl restart all-my-trips
sudo systemctl status all-my-trips --no-pager -l
sudo journalctl -u all-my-trips -n 100 --no-pager
```

정상 기준:

- `Active: active (running)`
- 활성 프로필이 `prod`
- Hikari가 PostgreSQL 연결 성공
- Tomcat이 8080에서 시작

내부 확인:

```bash
curl -i http://127.0.0.1:8080/api/v1/test
curl -I http://127.0.0.1:8080/home
sudo nginx -t
sudo systemctl is-active nginx
```

## 8. main 병합 후 자동배포

프로젝트의 자동배포는 `main`에 코드가 반영될 때 실행됩니다.

```text
feature 브랜치 -> develop PR/검수 -> develop
develop -> main PR/검수 -> main 병합
main push -> GitHub Actions 자동배포
```

`develop`은 여러 기능을 합쳐 테스트하는 브랜치이고, `main`은 실제 운영 배포 기준입니다. 따라서 feature 또는 develop에 push했다고 운영 서버가 바뀌지 않습니다.

GitHub Actions의 동작:

1. Java 21로 Gradle 빌드와 테스트를 실행합니다.
2. 실행 가능한 JAR를 만듭니다.
3. OIDC 임시 권한을 받아 S3에 JAR를 올립니다.
4. SSM으로 EC2의 `deploy.sh`를 실행합니다.
5. 새 JAR를 `current.jar`로 연결합니다.
6. systemd가 `all-my-trips`를 재시작합니다.

Actions에서 `Build Spring Boot`와 `Deploy to EC2`가 모두 성공해야 배포 완료입니다.

## 9. 팀원이 작업할 때 필요한 범위

일반 기능 개발자는 EC2 환경 파일이나 배포 스크립트를 매번 수정하지 않습니다.

평소 작업:

```bash
git fetch origin
git switch develop
git pull origin develop
git switch <your-feature-branch>
git merge develop
```

이후 본인 기능을 로컬에서 실행하고 PR을 `develop`으로 보냅니다. 운영 배포와 환경값 변경은 팀장이 담당합니다.

## 10. 자주 발생한 문제

| 증상 | 원인 | 해결 |
|---|---|---|
| `localhost:8080` 연결 실패 | Spring Boot가 실행되지 않음 | 실행 로그에서 `Started` 확인 |
| SSH 22 timeout | EC2 중지 또는 보안 그룹 IP 불일치 | EC2 실행과 현재 IP `/32` 확인 |
| SSH 키 권한 오류 | PEM을 다른 Windows 계정도 읽을 수 있음 | 파일 보안 권한에서 본인만 읽도록 제한 |
| 15432가 LISTENING이 아님 | SSH 터널이 종료됨 | 터널 CMD를 다시 실행하고 창 유지 |
| 회원가입 성공인데 DB에서 안 보임 | 다른 DB·프로필로 실행 | JDBC URL, DB명, 프로필과 DBeaver 연결 확인 |
| EC2 서비스 시작 실패 | 환경값 오류 또는 RDS 중지 | `journalctl`, `nc`, `app.env` 확인 |
| 배포했는데 서버가 안 바뀜 | main이 아닌 브랜치에만 반영 | main 병합과 Actions 성공 여부 확인 |

## 11. 보안 규칙

- DB 비밀번호, PEM, API Key를 GitHub, Wiki, Issue, PR, 채팅방에 올리지 않습니다.
- RDS 5432를 `0.0.0.0/0`으로 열지 않습니다.
- EC2 8080은 외부에 열지 않고 Nginx를 통해 접속합니다.
- 운영 환경값은 `/opt/all-my-trips/shared/app.env`에서 관리합니다.
- 비밀번호가 터미널이나 캡처에 노출되면 즉시 교체합니다.
- 마스터 DB 계정보다 권한을 제한한 애플리케이션 전용 계정을 권장합니다.

## 12. 최종 확인표

- [ ] EC2와 RDS가 실행 중이다.
- [ ] 로컬 SSH 터널의 15432가 LISTENING이다.
- [ ] Spring Boot가 `local` 프로필과 RDS 환경값으로 실행된다.
- [ ] 회원가입 201, 중복 이메일 409를 확인했다.
- [ ] DBeaver의 `users` 테이블에서 저장 결과를 확인했다.
- [ ] EC2 `app.env`가 `prod`이며 권한이 640이다.
- [ ] EC2에서 RDS 5432 연결이 성공한다.
- [ ] `all-my-trips`, Nginx가 active 상태다.
- [ ] main 병합 후 GitHub Actions 두 작업이 성공했다.
- [ ] 외부 도메인에서 회원가입·로그인·페이지 이동·로그아웃을 확인했다.

## 13. 관련 Wiki

- [AWS EC2와 GitHub Actions 자동배포](AWS-EC2-GitHub-Actions-자동배포)
- [PostgreSQL RDS와 DBeaver SSH 터널 연결](PostgreSQL-RDS-DBeaver-SSH-터널-연결)
- [도메인·Cloudflare·Nginx·HTTPS 설정](도메인-Cloudflare-Nginx-HTTPS)
- [AWS EC2·RDS 비용 절감 Scheduler](AWS-EC2-RDS-비용-절감-Scheduler)

> 문서의 `<...>` 값은 실제 값으로 교체해서 사용합니다. 실제 비밀번호·키·엔드포인트는 공개 문서에 기록하지 않습니다.

