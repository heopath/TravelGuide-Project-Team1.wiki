# EC2 운영 환경변수 및 API 키 관리

> 이 문서는 운영 EC2에 API 키와 환경변수를 추가·변경·확인하는 기준 절차입니다.  
> API 발급 내역과 개별 연동 설명은 [[외부 API 발급 및 관리 현황|All-My-Trips-외부-API-발급-및-관리-현황]]을 함께 확인합니다.

## 1. 가장 중요한 원칙

- 실제 API 키, 비밀번호, Secret 값은 Wiki·GitHub Issue·PR·커밋·메신저에 기록하지 않습니다.
- 문서에는 환경변수 이름과 `SET`/`MISSING` 상태만 기록합니다.
- IntelliJ에 등록한 환경변수는 EC2로 자동 복사되지 않습니다.
- GitHub Actions 배포는 새 JAR를 배포할 뿐 EC2의 환경변수 파일을 갱신하지 않습니다.
- 운영 환경변수는 EC2의 `/opt/all-my-trips/shared/app.env`에서 관리합니다.
- `app.env` 변경 내용은 서비스가 다시 시작될 때 적용됩니다.
- 운영 Flyway는 V8 이력 불일치가 해결되기 전까지 반드시 `false`로 유지합니다.

## 2. 운영 기준 정보

| 항목 | 현재 기준 |
|---|---|
| systemd 서비스 | `all-my-trips` |
| 환경변수 파일 | `/opt/all-my-trips/shared/app.env` |
| 운영 프로필 | `prod,ai,prod-ai-rag` |
| Flyway | `SPRING_FLYWAY_ENABLED=false` |
| 배포 방식 | GitHub Actions → S3 → EC2 SSM → JAR 교체 → 서비스 재시작 |
| 환경변수 적용 시점 | 배포 또는 수동 재시작 시 |

환경변수 파일이 실제 서비스에 연결되어 있는지 확인합니다.

```bash
sudo systemctl cat all-my-trips | grep EnvironmentFile
```

기대 결과:

```text
EnvironmentFile=/opt/all-my-trips/shared/app.env
```

## 3. 현재 API 키 목록

기준일: 2026-08-16

| 환경변수 | 용도 | 운영 상태 | 없을 때의 영향 | 비고 |
|---|---|---:|---|---|
| `COHERE_API_KEY` | AI 채팅과 Cohere 임베딩 | SET | `ai` 프로필 기동 또는 AI 호출 실패 | 운영 AI·RAG 필수 |
| `KAKAO_MAPS_JAVASCRIPT_KEY` | 브라우저 카카오 지도 표시 | SET | 지도 기능 제한 | Kakao JavaScript 키 |
| `KAKAO_REST_API_KEY` | 카카오 실제 장소 검색 | SET | 실제 장소 검색을 건너뛰고 기존 AI 흐름 유지 | Kakao REST API 키 |
| `KMA_WEATHER_SERVICE_KEY` | 기상청 날씨 조회 | SET | 실시간 날씨 조회 제한 | 공공데이터포털 서비스 키 |
| `TAGO_SERVICE_KEY` | TAGO 국내 항공편 정보 | SET | 실 항공편 공급자 비활성 또는 빈 결과 | 공공데이터포털 서비스 키 |
| `TOUR_API_SERVICE_KEY` | TourAPI 숙소명·주소·사진·좌표 조회 | SET | 운영 숙소 검색 결과가 비어 있을 수 있음 | 공공데이터포털 서비스 키 |
| `LITEAPI_SANDBOX_API_KEY` | LiteAPI 실습용 숙박 요금 | SET | 로컬 실습 요금 미제공 | 운영 `prod`에서는 호출 차단됨 |
| `TRAVELPAYOUTS_TOKEN` | Travelpayouts 항공 가격 조회 | SET | 공시운임만 표시될 수 있음 | `TRAVELPAYOUTS_MARKER`와 함께 관리 |
| `TRAVELPAYOUTS_MARKER` | Travelpayouts 계정·제휴 식별 | SET | 가격·딥링크 보강 제한 | Token과 한 쌍으로 확인 |
| `FLIGHT_AFFILIATE_ID` | 항공 딥링크 제휴 식별자 | MISSING | 일반 딥링크 사용 | 선택 설정 |
| `FLIGHT_AFFILIATE_PARAM` | 제휴 식별자 쿼리 이름 | MISSING | 기본값 `aid` 사용 | 선택 설정 |
| `GEMINI_API_KEY` | **AI 여행계획 생성**(`/api/v1/ai-trip-plans/generate`) | SET | **오류 없이 가짜 일정을 반환** — 아래 경고 참고 | 지우면 안 됩니다 |

> **`GEMINI_API_KEY`를 제거하지 마세요.**
>
> 2026-08-16 이전까지 이 표에 "현재 코드에서 미사용, 제거 후보"로 적혀 있었으나 **사실이 아닙니다.**
>
> AI **대화**(가이드)와 AI **여행계획 생성**은 서로 다른 길로 갑니다.
>
> | 기능 | 사용하는 것 |
> |---|---|
> | AI 가이드 대화 | Spring AI `ChatModel` → `COHERE_API_KEY` |
> | **AI 여행계획 생성** | `AiTripPlanService`가 `gemini.api-key`로 **Gemini REST 직접 호출** |
>
> 여행계획 생성 코드는 `@Value("${gemini.api-key:}")`로 값을 읽고, **비어 있으면 예외를 던지지 않고 서버가 만든 가짜 일정(mock)을 200으로 돌려줍니다.**
>
> 그래서 이 키를 지워도 화면은 정상으로 보입니다. 사용자는 진짜 AI 추천을 받은 줄 알고 가짜 일정을 받게 되고, 로그에도 아무것도 남지 않습니다. **조용히 틀리는 쪽이라 알아채기 어렵습니다.**
>
> 관련: [#234](https://github.com/heopath/TravelGuide-Project-Team1/issues/234)

### 운영 정리 후보

- `LITEAPI_SANDBOX_API_KEY`: 운영 코드가 호출을 차단합니다. 운영에서 실습 키를 보관할 이유가 없으면 제거할 수 있습니다.
- 제거는 배포 검증과 롤백 가능 기간이 끝난 뒤 별도 작업으로 진행합니다.
- **제거 후보로 올리기 전에 반드시 코드에서 직접 확인합니다.** properties 파일만 grep하면 `@Value("${...}")`로만 주입되는 값(`gemini.api-key`, `kakao.local.rest-api-key` 등)이 "쓰지 않는 것"으로 잘못 잡힙니다. `GEMINI_API_KEY`가 그렇게 제거 후보에 올랐습니다.

  ```bash
  # properties와 코드를 함께 본다
  grep -rn "GEMINI_API_KEY\|gemini.api-key" src/
  ```

## 4. 같은 파일에서 관리하는 인프라 설정

다음 값은 API 키는 아니지만 애플리케이션 기동에 필요하므로 `app.env`에서 함께 관리합니다.

| 환경변수 | 용도 | 주의사항 |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | 활성 프로필 | 운영 전체 기능은 `prod,ai,prod-ai-rag` |
| `SPRING_FLYWAY_ENABLED` | 자동 DB 마이그레이션 | 현재 반드시 `false` 유지 |
| `SPRING_DATASOURCE_URL` | PostgreSQL RDS 주소 | 비밀값으로 취급 |
| `SPRING_DATASOURCE_USERNAME` | DB 계정 | 비밀값으로 취급 |
| `SPRING_DATASOURCE_PASSWORD` | DB 비밀번호 | 비밀값으로 취급 |
| `SPRING_DATA_REDIS_HOST` | Redis 주소 | 내부 인프라 정보 |
| `SPRING_DATA_REDIS_PORT` | Redis 포트 | 기본값 `6379` |
| `SPRING_DATA_REDIS_PASSWORD` | Redis 비밀번호 | 비밀값으로 취급 |
| `SPRING_DATA_REDIS_DATABASE` | Redis DB 번호 | 기본값 `0` |

### 티켓 예약 대기열 (v0.6.0~)

**전부 기본값이 있어 `app.env`에 넣지 않아도 기동합니다.** 아래 값은 바꾸고 싶을 때만 넣습니다. 기본값은 `application.properties`에 있습니다.

| 환경변수 | 기본값 | 뜻 |
|---|---|---|
| `BOOKING_QUEUE_CAPACITY_PER_SECOND` | `5` | 초당 입장시키는 인원 |
| `BOOKING_QUEUE_ENTRY_TTL` | `10m` | 대기표 유효 시간 |
| `BOOKING_QUEUE_ADMISSION_TTL` | `2m` | 입장 후 예약을 시작해야 하는 시간 |
| `BOOKING_QUEUE_PROCESSING_TTL` | `30s` | 예약 처리 중으로 잡아두는 시간 |
| `BOOKING_QUEUE_COMPLETED_TTL` | `2m` | 완료 표시를 남겨두는 시간 |

**기본값 `5`를 그대로 두기를 권합니다.** 부하 테스트 2회차에서 나온 결론입니다(VU 30·재고 10 조건).

| capacity | 대기 p95 | 응답 시간 p95 |
| ---: | ---: | ---: |
| 2 | 40.8초 | — |
| **5 (기본)** | **15.0초** | **255ms** |
| 10 | 6.0초 | 895ms |

**줄을 짧게 만들면 창구가 느려집니다.** capacity를 두 배로 올리면 대기는 60% 줄지만 응답은 3.5배 느려집니다. 같은 재고를 두고 DB에서 동시에 다투기 때문입니다. 어느 값에서도 재고를 넘겨 팔지는 않았습니다.

숫자를 읽을 때 주의할 점이 있습니다. 대기 시간은 서버 지연이 아니라 **사용자 체감**이고, 화면이 3초 주기로 순번을 확인하므로 그 주기만큼 올림됩니다. capacity와 폴링 주기는 함께 봐야 합니다.

측정 상세는 `docs/qa/booking-queue-load-test-results.md`에 있습니다.

## 5. EC2에 새 키 추가하는 표준 절차

### 5.1 코드에서 환경변수 이름 확인

새 키를 추가하기 전에 `application.properties` 또는 관련 프로필 파일에서 실제 환경변수 이름을 확인합니다.

예시:

```properties
kakao.local.rest-api-key=${KAKAO_REST_API_KEY:}
```

- 왼쪽은 Spring 설정 이름입니다.
- `${...}` 안의 `KAKAO_REST_API_KEY`가 EC2에 등록할 환경변수 이름입니다.
- 이름을 추측해서 추가하지 않습니다.

### 5.2 공급자 콘솔에서 키 보안 제한 확인

- 브라우저 키: 허용 도메인과 허용 API를 제한합니다.
- 서버 키: 허용 API와 가능하면 운영 서버 IP를 제한합니다.
- Sandbox 키와 운영 키를 구분합니다.
- 키 별칭에 서비스·환경·용도를 포함합니다.
- 키 값을 Wiki나 Issue에 복사하지 않습니다.

### 5.3 EC2 접속

```powershell
ssh -i "C:\path\to\amt-prod-key.pem" ec2-user@<EC2_PUBLIC_IP>
```

### 5.4 변경 전 백업

```bash
sudo cp -p \
  /opt/all-my-trips/shared/app.env \
  "/opt/all-my-trips/shared/app.env.backup-$(date +%Y%m%d-%H%M%S)"
```

### 5.5 환경변수 편집

```bash
sudoedit /opt/all-my-trips/shared/app.env
```

한 줄에 하나씩 등록합니다.

```properties
NEW_API_KEY=실제_값
```

- `export`를 붙이지 않습니다.
- 동일한 이름을 두 번 작성하지 않습니다.
- 실제 값은 EC2 편집 화면에 직접 입력합니다.
- 명령어 인자에 실제 키를 적지 않습니다. 셸 히스토리에 남을 수 있습니다.

### 5.6 값 노출 없이 저장 여부 확인

```bash
for key in NEW_API_KEY
do
  if sudo grep -q "^${key}=." /opt/all-my-trips/shared/app.env
  then
    echo "$key=SET"
  else
    echo "$key=MISSING"
  fi
done
```

`sudo cat /opt/all-my-trips/shared/app.env`는 모든 비밀값을 화면에 노출하므로 사용하지 않습니다.

### 5.7 적용 시점 선택

배포 직전이라면 직접 재시작하지 않고 배포의 서비스 재시작을 이용합니다.

즉시 적용해야 한다면 다음 명령을 사용합니다.

```bash
sudo systemctl restart all-my-trips
```

`app.env` 내용만 변경한 경우 `systemctl daemon-reload`는 필요하지 않습니다.

### 5.8 적용 결과 확인

```bash
sudo systemctl status all-my-trips --no-pager
curl -fsS http://127.0.0.1:8080/actuator/health
sudo journalctl -u all-my-trips -n 100 --no-pager
```

기대 결과:

- 서비스 상태: `active (running)`
- 헬스 체크: `UP`
- 로그: 키 누락, 인증 실패, 프로필 기동 실패가 없음

## 6. 운영에 등록된 키를 한 번에 점검하는 명령

다음 명령은 실제 값을 출력하지 않고 `SET` 또는 `MISSING`만 보여줍니다.

```bash
for key in \
  COHERE_API_KEY \
  KAKAO_MAPS_JAVASCRIPT_KEY \
  KAKAO_REST_API_KEY \
  KMA_WEATHER_SERVICE_KEY \
  TAGO_SERVICE_KEY \
  TOUR_API_SERVICE_KEY \
  LITEAPI_SANDBOX_API_KEY \
  TRAVELPAYOUTS_TOKEN \
  TRAVELPAYOUTS_MARKER \
  FLIGHT_AFFILIATE_ID \
  FLIGHT_AFFILIATE_PARAM
do
  if sudo grep -q "^${key}=." /opt/all-my-trips/shared/app.env
  then
    echo "$key=SET"
  else
    echo "$key=MISSING"
  fi
done
```

프로필과 Flyway는 비밀값이 아니므로 실제 값을 확인합니다.

```bash
sudo grep '^SPRING_PROFILES_ACTIVE=' /opt/all-my-trips/shared/app.env
sudo grep '^SPRING_FLYWAY_ENABLED=' /opt/all-my-trips/shared/app.env
```

기대 결과:

```text
SPRING_PROFILES_ACTIVE=prod,ai,prod-ai-rag
SPRING_FLYWAY_ENABLED=false
```

## 7. 실행 중인 프로세스가 실제로 읽었는지 확인

`app.env` 파일을 수정했더라도 서비스를 재시작하지 않으면 실행 중인 Java 프로세스에는 아직 반영되지 않습니다.

```bash
pid=$(sudo systemctl show -p MainPID --value all-my-trips)

for key in COHERE_API_KEY KAKAO_REST_API_KEY TOUR_API_SERVICE_KEY
do
  if sudo sh -c "tr '\0' '\n' < /proc/$pid/environ" | grep -q "^${key}=."
  then
    echo "$key=LOADED"
  else
    echo "$key=NOT_LOADED"
  fi
done
```

프로필 확인:

```bash
pid=$(sudo systemctl show -p MainPID --value all-my-trips)
sudo sh -c "tr '\0' '\n' < /proc/$pid/environ" \
  | grep '^SPRING_PROFILES_ACTIVE='
```

## 8. 키 교체와 제거

### 키 교체

1. 공급자 콘솔에서 새 키를 발급합니다.
2. 기존 키를 바로 폐기하지 않습니다.
3. EC2 `app.env`를 백업합니다.
4. `sudoedit`으로 새 키를 입력합니다.
5. 서비스를 재시작하고 헬스 체크와 실제 기능을 확인합니다.
6. 정상 동작을 확인한 뒤 공급자 콘솔에서 이전 키를 폐기합니다.
7. Wiki에는 교체 날짜와 테스트 결과만 기록하고 키 값은 기록하지 않습니다.

### 키 제거

1. 저장소에서 해당 환경변수가 더 이상 사용되지 않는지 검색합니다.
2. 롤백 대상 JAR가 해당 키를 필요로 하지 않는지 확인합니다.
3. `app.env`를 백업합니다.
4. `sudoedit`으로 해당 줄을 삭제합니다.
5. 서비스를 재시작하고 헬스 체크와 관련 기능을 확인합니다.

## 9. 문제 발생 시 복구

최근 백업 파일을 확인합니다.

```bash
sudo ls -1t /opt/all-my-trips/shared/app.env.backup-* | head
```

복구할 백업 파일을 정확히 선택한 후 원본으로 되돌립니다.

```bash
sudo cp -p \
  /opt/all-my-trips/shared/app.env.backup-YYYYMMDD-HHMMSS \
  /opt/all-my-trips/shared/app.env

sudo systemctl restart all-my-trips
curl -fsS http://127.0.0.1:8080/actuator/health
```

복구 시에도 `SPRING_FLYWAY_ENABLED=false`인지 반드시 확인합니다.

## 10. 새 API 키 추가 완료 기준

- [ ] 저장소에서 실제 환경변수 이름을 확인했다.
- [ ] 공급자 콘솔에서 허용 API·도메인·IP 제한을 적용했다.
- [ ] 실제 키 값을 Wiki·Issue·PR·메신저에 남기지 않았다.
- [ ] 로컬 IntelliJ 환경변수에 등록했다.
- [ ] EC2 `app.env`를 백업했다.
- [ ] EC2에 키를 등록했다.
- [ ] 필요한 Spring 프로필을 확인했다.
- [ ] `SET`/`MISSING` 방식으로 저장 여부를 확인했다.
- [ ] 배포 또는 재시작 후 실행 프로세스가 키를 읽었는지 확인했다.
- [ ] Actuator 헬스 체크가 `UP`이다.
- [ ] 해당 API를 사용하는 실제 화면 또는 API를 한 번 호출했다.
- [ ] 인증 실패나 키 노출 로그가 없는지 확인했다.
- [ ] 이 문서의 상태·기준일만 갱신했다.

## 11. 관련 문서

- [[Flyway DB 마이그레이션 버전 관리|Flyway-DB-마이그레이션-버전-관리]]
- [[외부 API 발급 및 관리 현황|All-My-Trips-외부-API-발급-및-관리-현황]]
- [[항공 예약 외부 API — TAGO·Travelpayouts|항공-예약-외부-API-TAGO-Travelpayouts]]
- [[EC2·GitHub Actions 자동배포|AWS-EC2-GitHub-Actions-자동배포]]
- [[PostgreSQL RDS·DBeaver 연결|PostgreSQL-RDS-DBeaver-SSH-터널-연결]]
