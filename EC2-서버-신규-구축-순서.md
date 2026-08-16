# EC2 서버 신규 구축 순서

빈 EC2에서 서비스가 뜰 때까지의 **순서**만 정리합니다. 각 단계의 자세한 내용은 기존 문서에 있으므로 여기서 다시 쓰지 않고 링크만 겁니다.

이 문서가 따로 있는 이유는, 필요한 내용이 문서 넷에 흩어져 있어 **처음 세우는 사람이 무엇을 먼저 해야 하는지 알 수 없기 때문**입니다. 순서를 틀리면 뒤 단계가 실패합니다.

> 기준일: 2026-08-16

---

## 순서 한눈에

| | 단계 | 문서 | 이 단계가 끝났다는 것 |
|---:|---|---|---|
| 1 | EC2·보안 그룹·IAM 역할 | [[EC2·GitHub Actions 자동배포\|AWS-EC2-GitHub-Actions-자동배포]] §4~5 | SSM으로 명령이 들어간다 |
| 2 | RDS 연결과 **DB 확장** | [[PostgreSQL RDS·DBeaver 연결\|PostgreSQL-RDS-DBeaver-SSH-터널-연결]] · [[Flyway DB 마이그레이션\|Flyway-DB-마이그레이션-버전-관리]] | 확장 5개가 보인다 |
| 3 | 마이그레이션 적용 | [[Flyway DB 마이그레이션\|Flyway-DB-마이그레이션-버전-관리]] §7 | `flyway_schema_history`가 최신 버전 |
| 4 | 환경변수 파일과 systemd | [[EC2 운영 환경변수·API 키 관리\|EC2-운영-환경변수-및-API-키-관리]] · 자동배포 §6 | 서비스가 기동한다 |
| 5 | Nginx·HTTPS·Cloudflare | [[도메인·Cloudflare·HTTPS\|도메인-Cloudflare-Nginx-HTTPS]] | 도메인으로 화면이 열린다 |
| 6 | 자동배포 연결 | [[EC2·GitHub Actions 자동배포\|AWS-EC2-GitHub-Actions-자동배포]] §7~8 | `main` 푸시로 배포된다 |

---

## 순서를 틀리면 실패하는 곳

### 2번이 3번보다 먼저입니다 — DB 확장

`V10__vector_store.sql`은 **확장이 이미 설치돼 있다는 전제**로 만들어져 있습니다. `hstore`나 `uuid-ossp`가 없으면 그 지점에서 마이그레이션이 멈춥니다.

```bash
# 관리자 계정으로 한 번만
psql -f database/init/create_extensions.sql
```

확인:

```sql
SELECT extname FROM pg_extension
WHERE extname IN ('citext','pgcrypto','vector','hstore','uuid-ossp');
-- 5개가 나와야 합니다
```

자세한 이유는 [[Flyway DB 마이그레이션|Flyway-DB-마이그레이션-버전-관리]]의 "DB 확장은 마이그레이션과 분리한다"에 있습니다.

> **도커로 로컬을 세울 때도 같습니다.** `docker-entrypoint-initdb.d`는 **데이터 디렉터리가 비어 있을 때만** 실행됩니다. 이미 쓰던 볼륨을 재사용하면 뒤에 `create_extensions.sql`에 추가된 확장이 반영되지 않아 V10이 실패합니다. 그때는 위 SQL을 직접 실행합니다.

### 3번이 4번보다 먼저입니다 — Flyway는 꺼져 있습니다

운영은 `SPRING_FLYWAY_ENABLED=false`입니다. **앱이 스키마를 만들어주지 않습니다.** 마이그레이션을 먼저 적용하고 앱을 띄웁니다.

---

## 세운 뒤 반드시 확인할 것

### Nginx가 원래 접속 IP를 넘기는지

[[도메인·Cloudflare·HTTPS|도메인-Cloudflare-Nginx-HTTPS]] §6에 `X-Forwarded-For`가 들어 있습니다. **문서에 있다고 서버에 있는 것은 아닙니다** — 이전 서버에서 실제로 어긋나 있었고, 그 결과 관리자 조작 이력의 접속 IP가 전부 `::1`로 남았습니다([#218](https://github.com/heopath/TravelGuide-Project-Team1/issues/218)).

nginx는 `proxy_set_header`를 **현재 단계에 하나라도 있으면 바깥 것을 전부 버립니다.** 앱으로 가는 `location` 블록 안에 아래 네 줄이 모두 있는지 직접 확인합니다.

```nginx
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

**확인 방법**: 관리자로 아무 조작이나 한 뒤 관리자 화면의 조작 이력을 엽니다. 접속 IP가 전부 로컬 주소면 화면이 그 사실을 알려줍니다. 그 안내가 안 뜨면 정상입니다.

### 8080이 바깥에 열려 있지 않은지

앱은 `server.forward-headers-strategy=framework`라 **누가 보낸 `X-Forwarded-For`든 그대로 믿습니다.** nginx만 앱에 닿을 수 있으면 괜찮지만, 8080이 인터넷에 열려 있으면 아무나 헤더를 위조해 감사 로그에 원하는 IP를 남길 수 있습니다.

```bash
sudo ss -lntp | grep -E ':80|:443|:8080'
```

보안 그룹에서도 8080이 열려 있지 않은지 함께 확인합니다.

### 환경변수가 실제로 읽혔는지

키를 `app.env`에 넣는 것과 **실행 중인 프로세스가 읽은 것**은 다릅니다. 환경변수는 재시작할 때만 반영됩니다. 확인 절차는 [[EC2 운영 환경변수·API 키 관리|EC2-운영-환경변수-및-API-키-관리]] §7에 있습니다.

> **`GEMINI_API_KEY`를 빠뜨리지 마세요.** 없어도 앱은 정상 기동하고 화면도 멀쩡해 보이지만, AI 여행계획 생성이 **오류 없이 가짜 일정을 돌려줍니다.** 조용히 틀리는 쪽이라 알아채기 어렵습니다.

---

## 대기열은 Redis가 필요합니다

티켓 예약 대기열(v0.6.0~)은 순번과 입장 토큰을 Redis에 둡니다. `SPRING_DATA_REDIS_*`가 비어 있으면 대기열이 동작하지 않습니다.

대기열 설정값은 전부 기본값이 있어 따로 넣지 않아도 됩니다. 값과 권장 근거는 [[EC2 운영 환경변수·API 키 관리|EC2-운영-환경변수-및-API-키-관리]] §4에 있습니다.

---

## 완료 기준

- [ ] 확장 5개 설치됨
- [ ] `flyway_schema_history`가 저장소의 최신 마이그레이션과 같음
- [ ] `systemctl status all-my-trips`가 active
- [ ] 도메인으로 메인 화면이 열림
- [ ] 로그인 후 마이페이지가 열림
- [ ] 관리자 조작 이력에 IP가 로컬 주소로만 남지 않음
- [ ] `main` 푸시 시 GitHub Actions 배포가 끝까지 성공

---

## 관련 문서

- [[EC2·GitHub Actions 자동배포|AWS-EC2-GitHub-Actions-자동배포]]
- [[EC2 운영 환경변수·API 키 관리|EC2-운영-환경변수-및-API-키-관리]]
- [[Flyway DB 마이그레이션 버전 관리|Flyway-DB-마이그레이션-버전-관리]]
- [[도메인·Cloudflare·HTTPS|도메인-Cloudflare-Nginx-HTTPS]]
- [[PostgreSQL RDS·DBeaver 연결|PostgreSQL-RDS-DBeaver-SSH-터널-연결]]
- [[백엔드 개발 규칙 및 알려진 함정|백엔드-개발-규칙-및-알려진-함정]]
