# Flyway DB 마이그레이션 버전 관리

> 이 문서는 All My Trips의 DB 변경 이력을 한곳에서 관리하기 위한 기준 문서입니다.
> 기준일: 2026-08-11 / 저장소 `develop` 기준 최신 버전: **V16**

## 1. 왜 이 문서가 필요한가

기능을 추가하면서 테이블·컬럼·인덱스가 계속 늘어납니다. 개발자마다 SQL을 따로 실행하면 어떤 DB에는 테이블이 있고 다른 DB에는 없는 문제가 생깁니다.

Flyway는 DB 변경 SQL을 버전 순서대로 실행하고 `flyway_schema_history` 테이블에 실행 기록을 남깁니다. 쉽게 말하면 다음과 같습니다.

- **마이그레이션**: DB 구조를 바꾸는 SQL 파일
- **버전**: SQL을 실행할 순서 번호 (`V1`, `V2`, ...)
- **Flyway**: 아직 적용하지 않은 SQL을 순서대로 실행하는 도구
- **이력 테이블**: DB에 어떤 SQL을 실행했는지 남기는 영수증
- **체크섬(checksum)**: 적용 당시 SQL 파일의 내용이 나중에 바뀌지 않았는지 확인하는 값

버전 관리를 지키면 로컬·테스트·운영 DB의 구조를 같은 상태로 유지할 수 있고, 장애가 발생했을 때 어떤 변경부터 문제가 생겼는지도 찾을 수 있습니다.

## 2. 현재 기준과 원본 위치

| 항목 | 현재 기준 |
|---|---|
| 마이그레이션 원본 | `database/migration/` |
| 저장소 최신 버전 | `V16__link_ticket_reservations_to_trip.sql` |
| 로컬 Flyway | `spring.flyway.enabled=true` |
| 운영 Flyway | `SPRING_FLYWAY_ENABLED=false` |
| 운영 자동 실행을 끈 이유 | 운영 이력의 V8과 저장소 V8이 서로 다른 SQL이어서 자동 검증이 실패할 수 있음 |
| DB 확장 설치 | Flyway가 아닌 DB 관리자 작업 |

`database/schema/all_my_trips_schema.sql`은 전체 구조를 읽거나 새 DB 설계를 확인하기 위한 통합 문서입니다. 실제 버전 이력의 기준은 반드시 `database/migration/` 파일과 `flyway_schema_history`입니다.

저장소의 로컬 예시는 DB 이름을 `all_my_trips`로 쓰는 곳이 있지만 현재 운영 RDS DB 이름은 `all_my_trip`입니다. 운영 명령을 실행할 때 예시 이름을 그대로 복사하지 말고 `current_database()`로 실제 접속 대상을 먼저 확인합니다.

운영 DB가 최신 버전인지는 배포된 코드나 파일 개수만 보고 판단하지 않습니다. 반드시 운영 DB 이력을 조회합니다.

```sql
SELECT installed_rank,
       version,
       description,
       script,
       checksum,
       installed_by,
       installed_on,
       execution_time,
       success
FROM flyway_schema_history
ORDER BY installed_rank;
```

## 3. 버전별 추가 이유와 내용

### V1~V7: 최초 DB 구조

V1~V7은 2026-07-24에 최초 추가되었고 초기 개발 중인 2026-07-29에 구조가 조정되었습니다.

| 버전 | 파일 | 왜 추가했나 | 주요 내용 |
|---:|---|---|---|
| V1 | `V1__member_and_place.sql` | 회원과 추천 장소 기능의 기본 데이터를 저장하기 위해 | 회원, 여행 스타일, 사용자 취향, 장소, 장소 이미지, 장소별 스타일, 즐겨찾기 |
| V2 | `V2__trip_and_itinerary.sql` | 사용자가 여행 계획과 날짜별 일정을 만들 수 있게 하기 위해 | 여행, 여행별 스타일, 여행 일자, 일정 항목, 공유 링크 |
| V3 | `V3__ai_and_recommendation.sql` | AI 대화와 추천 결과·사용자 반응을 저장하기 위해 | AI 대화 세션·메시지, AI 요청 이력, 추천 세션·결과·행동 이벤트 |
| V4 | `V4__travel_record.sql` | 완료한 여행의 기록과 사진을 남기기 위해 | 여행 기록, 여행 기록 이미지 |
| V5 | `V5__travel_record_social.sql` | 여행 기록에 댓글·좋아요·공유·신고 기능을 붙이기 위해 | 댓글과 답글, 좋아요, 공유 이력, 신고와 처리 상태 |
| V6 | `V6__admin_operation.sql` | 관리자 운영 기능과 변경 추적을 준비하기 위해 | 추천 테마, 테마별 장소·스타일, 장소 동기화 작업·오류, 관리자 감사 로그 |
| V7 | `V7__ticket_reservation.sql` | 티켓·액티비티의 상품, 재고, 모의 예약 흐름을 저장하기 위해 | 상품·옵션·시간대·재고, 예약·예약 항목, 모의 결제, 발급 티켓, 검증 로그 |

### V8~V16: 기능 단위 추가

| 버전 | 추가일 | 파일 | 왜 추가했나 | 주요 내용과 최종 상태 |
|---:|---|---|---|---|
| V8 | 2026-08-05 | `V8__ai_chat_history_persistence.sql` | AI 대화를 DB에 오래 보관하고 Redis 장애 후에도 복구하기 위해 | 사용자·여행별 활성 대화 1개만 허용하는 유일 인덱스, 메시지 순서 조회 인덱스 |
| V9 | 2026-08-07 | `V9__flight_booking.sql` | 외부 항공 예약 사이트로 이동한 뒤 사용자가 선택·예약 여부를 관리하기 위해 | 항공 선택 정보와 당시 표시 가격, 외부 이동 이력, 사용자 예약 표시, 예약번호 |
| V10 | 2026-08-10 | `V10__vector_store.sql` | Cohere 임베딩을 이용한 RAG 장소 검색을 위해 | 1536차원 `vector_store`, HNSW 검색 인덱스 |
| V11 | 2026-08-11 | `V11__accommodation_booking.sql` | 선택한 숙소와 외부 예약 사이트 이동·복귀 상태를 저장하기 위해 | 숙소 선택 정보와 당시 표시 가격, 숙박 기간, 외부 이동 이력, 사용자 예약 표시, 예약번호 |
| V12 | 2026-08-11 | `V12__place_review.sql` | 사용자가 장소별 평점과 후기를 작성하기 위해 | 장소 후기, 별점, 방문 인증 여부, 공개·숨김 상태 |
| V13 | 2026-08-11 | `V13__reconcile_ai_chat_history_indexes.sql` | 저장소 밖의 다른 V8이 적용된 DB에서도 원래 V8의 AI 인덱스를 안전하게 만들기 위해 | V8의 인덱스 2개를 `IF NOT EXISTS`로 다시 생성하는 보정용 버전 |
| V14 | 2026-08-11 | `V14__support_center.sql` | 회원 문의 접수와 관리자 답변 구조를 추가하기 위해 | 문의 테이블과 답변 테이블을 생성 |
| V15 | 2026-08-11 | `V15__remove_support_replies.sql` | 이미 적용될 수 있는 V14를 수정하지 않고 답변 테이블 책임을 다른 모듈로 분리하기 위해 | `support_replies`만 제거. 최종적으로 `support_inquiries`는 남고 `support_replies`는 없음 |
| V16 | 2026-08-11 | `V16__link_ticket_reservations_to_trip.sql` | 티켓 모의 예약을 현재 여행과 연결하고 중복 요청을 막기 위해 | `reservations.trip_id`, `request_key`, 여행별 조회 인덱스, 요청키 유일 인덱스 |

현재 다음 번호 후보는 V17이지만, 새 파일을 만들기 직전에 반드시 `develop`을 갱신하고 최신 번호를 다시 확인합니다.

```bash
git pull origin develop
ls database/migration
```

## 4. 절대 지켜야 하는 규칙

### 이미 공유되거나 적용된 파일은 수정하지 않는다

한 번 `develop`에 병합되었거나 어느 DB에 적용된 마이그레이션은 파일명과 SQL 내용을 바꾸지 않습니다.

잘못된 예:

```text
V14 SQL을 직접 수정
V14 파일 이름 변경
V14를 삭제하고 다른 V14 생성
```

올바른 예:

```text
V14의 문제를 V15에서 수정
V15의 문제를 V16에서 수정
```

기존 파일을 바꾸면 Flyway가 저장해 둔 체크섬과 현재 파일이 달라져 검증 단계에서 멈춥니다. V14에서 만든 `support_replies`를 V15에서 제거한 이유도 이 규칙을 지키기 위해서입니다.

### 버전 번호를 동시에 사용하지 않는다

- 새 작업 전 `develop`의 최신 마이그레이션 번호를 확인합니다.
- 같은 시기에 DB 작업을 하는 팀원은 Issue 또는 메신저에 사용할 번호를 먼저 알립니다.
- 두 PR이 같은 번호를 사용했다면, 아직 병합·적용되지 않은 쪽이 최신 `develop`을 받은 뒤 번호를 바꿉니다.
- 이미 어느 DB에 적용한 번호는 임의로 다시 사용하지 않습니다.

### 파일 이름 형식을 통일한다

```text
V<번호>__<영문_소문자_설명>.sql
```

예시:

```text
V17__admin_place_audit.sql
```

버전 번호와 설명 사이에는 밑줄 2개(`__`)를 사용합니다.

### DB 확장은 마이그레이션과 분리한다

`citext`, `pgcrypto`, `vector`, `hstore`, `uuid-ossp` 확장은 DB 관리자 권한으로 한 번 설치합니다. 애플리케이션 계정에 확장 설치 권한을 주지 않습니다.

```sql
SELECT extname
FROM pg_extension
WHERE extname IN ('citext', 'pgcrypto', 'vector', 'hstore', 'uuid-ossp')
ORDER BY extname;
```

확장 설치 원본은 `database/init/create_extensions.sql`입니다. V10은 확장이 이미 설치되었다는 전제에서 `vector_store`를 만듭니다.

## 5. 새 마이그레이션 추가 절차

1. 최신 `develop`을 받습니다.
2. `database/migration/`과 운영 `flyway_schema_history`의 최신 번호를 확인합니다.
3. 팀에 사용할 다음 번호를 공유합니다.
4. `V<다음번호>__<설명>.sql`을 추가합니다.
5. 새 DB에서 V1부터 최신 버전까지 전부 실행되는지 확인합니다.
6. 기존 DB 복사본에서 직전 버전부터 새 버전만 적용되는지 확인합니다.
7. 기능 테스트와 SQL 검증 쿼리를 실행합니다.
8. PR에 추가 이유, 변경 테이블, 운영 영향, 복구 방법을 작성합니다.
9. 병합 직전 다시 최신 번호 중복 여부를 확인합니다.

PR에는 최소한 다음 내용을 적습니다.

```markdown
## DB 변경
- Flyway 버전: V17
- 추가 이유:
- 생성/변경/삭제 대상:
- 기존 데이터 처리 방법:
- 필요한 DB 확장 또는 권한:
- 예상 잠금·중단 영향:
- 적용 확인 SQL:
- 문제 발생 시 복구 방법:
```

`IF NOT EXISTS`는 중복 실행을 무조건 숨기기 위해 사용하지 않습니다. V13처럼 과거 이력을 보정해야 하는 이유가 명확할 때만 사용합니다.

## 6. 로컬 적용 방법

로컬은 기본적으로 Flyway 자동 실행을 사용합니다.

```properties
spring.flyway.enabled=true
```

절차:

1. 관리자 계정으로 `database/init/create_extensions.sql`을 한 번 실행합니다.
2. 애플리케이션 계정에 `public` 스키마의 `USAGE`, `CREATE` 권한이 있는지 확인합니다.
3. 애플리케이션을 실행합니다.
4. 로그와 `flyway_schema_history`에서 최신 버전의 `success=true`를 확인합니다.
5. 새로 만든 테이블·컬럼·인덱스를 직접 조회합니다.

검증 중 체크섬 불일치가 나오면 DB를 무조건 초기화하지 말고, 적용 이력과 파일 내용을 먼저 비교합니다.

## 7. 운영 적용 방법

현재 운영은 다음 설정을 유지합니다.

```properties
SPRING_FLYWAY_ENABLED=false
```

운영 V8 이력 문제가 해결되고 복제 DB에서 Flyway 검증까지 통과하기 전에는 `true`로 바꾸지 않습니다.

### 운영 적용 전

1. RDS 스냅샷 또는 복구 가능한 백업을 만듭니다.
2. 접속한 DB가 `all_my_trip`인지 확인합니다.
3. `public` 스키마인지 확인합니다.
4. `flyway_schema_history`의 마지막 성공 버전을 확인합니다.
5. 저장소에는 있지만 운영 이력에는 없는 버전을 작은 번호부터 정리합니다.
6. 각 SQL의 테이블·컬럼·인덱스 존재 여부를 먼저 확인합니다.

```sql
SELECT current_database(), current_schema(), current_user;

SELECT version, description, script, success
FROM flyway_schema_history
ORDER BY installed_rank;
```

### 수동 적용 시

- 빠진 버전을 반드시 번호 순서대로 실행합니다.
- SQL 실행 성공과 대상 구조 생성을 확인한 뒤에만 이력 행을 기록합니다.
- SQL이 실패했는데 이력만 성공으로 넣지 않습니다.
- 이미 구조가 존재하면 즉시 다시 실행하지 말고 누가 어떤 경로로 적용했는지 확인합니다.
- 수동 이력의 `script`와 `description`은 저장소 파일명과 정확히 맞춥니다.
- 체크섬을 임의 숫자로 만들지 않습니다. 현재 운영처럼 수동 관리가 불가피한 경우 `NULL` 기록은 검토자가 SQL 적용을 확인한 뒤에만 사용합니다.

수동 이력 기록 형식 예시입니다. 아래 값은 그대로 복사하지 말고 실제 버전과 파일명으로 바꿉니다.

```sql
INSERT INTO flyway_schema_history
    (installed_rank, version, description, type, script, checksum,
     installed_by, execution_time, success)
SELECT COALESCE(MAX(installed_rank), 0) + 1,
       '17',
       'admin place audit',
       'SQL',
       'V17__admin_place_audit.sql',
       NULL,
       current_user,
       0,
       TRUE
FROM flyway_schema_history;
```

적용 후에는 해당 기능 API와 화면, 애플리케이션 헬스 체크, 서비스 로그를 함께 확인합니다.

## 8. 운영 V8 불일치 사건

### 무엇이 다른가

운영 이력에서 확인된 V8은 다음과 같습니다.

```text
version: 8
description: trip draft snapshot
적용일: 2026-07-30
```

저장소의 V8은 다음과 같습니다.

```text
파일: V8__ai_chat_history_persistence.sql
추가일: 2026-08-05
내용: AI 대화 이력 인덱스 2개
```

즉, 파일 이름만 바뀐 것이 아니라 서로 다른 SQL이 같은 V8 번호를 사용했습니다. 이 상태에서 운영 Flyway를 켜면 새 마이그레이션 실행 전에 V8 검증에서 멈출 수 있습니다.

### V13을 추가한 이유

저장소 V8이 운영에서 실행되지 않았을 가능성이 있으므로 V13이 원래 V8의 인덱스를 `IF NOT EXISTS`로 다시 만듭니다.

```sql
SELECT indexname
FROM pg_indexes
WHERE schemaname = 'public'
  AND indexname IN (
      'uq_ai_chat_sessions_active_user_trip',
      'idx_ai_chat_messages_session_sequence'
  );
```

두 행이 나오면 필요한 AI 대화 인덱스가 존재합니다. 0행 또는 1행이면 V13 적용 여부를 확인해야 합니다.

### 안전한 해결 순서

1. 운영 RDS 스냅샷을 만듭니다.
2. 운영 `flyway_schema_history` 전체를 내보냅니다.
3. V1~현재 버전의 실제 테이블·컬럼·인덱스를 확인합니다.
4. V13의 인덱스 2개가 존재하는지 확인합니다.
5. 빠진 마이그레이션을 번호 순서대로 적용하고 검증합니다.
6. V8 이력 정리는 별도 DB 유지보수 작업으로 리뷰받아 진행합니다.
7. 운영 DB 복제본에서 Flyway 검증과 애플리케이션 기동을 먼저 시험합니다.
8. 검증이 끝난 뒤에만 운영 Flyway 자동 실행 여부를 다시 결정합니다.

`flyway repair` 또는 `flyway_schema_history` 직접 수정만 먼저 하면 저장소 V8 SQL이 실제로 실행되지 않았는데도 실행된 것처럼 보일 수 있습니다. 따라서 필요한 인덱스가 존재하는지 확인하기 전에는 이력부터 고치지 않습니다.

## 9. 현재 운영 DB 확인 체크리스트

- [ ] `current_database()`가 `all_my_trip`이다.
- [ ] `current_schema()`가 `public`이다.
- [ ] V1부터 이력 번호가 예상 순서로 존재한다.
- [ ] 모든 적용 이력의 `success`가 `true`다.
- [ ] 저장소 최신 버전 V16과 운영 마지막 버전을 비교했다.
- [ ] V8의 설명·파일명이 저장소와 다르다는 사실을 별도로 기록했다.
- [ ] V13의 AI 대화 인덱스 2개가 실제로 존재한다.
- [ ] V10의 `vector_store`와 HNSW 인덱스가 존재한다.
- [ ] V11의 숙소 테이블 2개가 존재한다.
- [ ] V12의 `place_reviews`가 존재한다.
- [ ] V14의 `support_inquiries`가 존재한다.
- [ ] V15 적용 후 `support_replies`가 없는 상태인지 확인했다.
- [ ] V16의 `reservations.trip_id`, `request_key`가 존재한다.
- [ ] 운영은 아직 `SPRING_FLYWAY_ENABLED=false`다.

빠진 객체를 한 번에 확인할 때는 다음 조회를 사용합니다.

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name IN (
      'vector_store',
      'accommodation_bookings',
      'accommodation_outbound_clicks',
      'place_reviews',
      'support_inquiries'
  )
ORDER BY table_name;

SELECT column_name
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'reservations'
  AND column_name IN ('trip_id', 'request_key')
ORDER BY column_name;
```

## 10. 배포·릴리스 완료 기준

- [ ] 새 버전 번호가 다른 PR과 겹치지 않는다.
- [ ] 새 DB 전체 마이그레이션 테스트가 통과한다.
- [ ] 기존 DB 업그레이드 테스트가 통과한다.
- [ ] 운영 백업 또는 스냅샷이 준비됐다.
- [ ] SQL 적용 결과와 이력 테이블이 일치한다.
- [ ] 애플리케이션 헬스 체크가 `UP`이다.
- [ ] 해당 DB를 사용하는 실제 API와 화면을 확인했다.
- [ ] 오류 로그와 500 응답이 없다.
- [ ] 릴리스 노트에 Flyway 버전과 DB 작업 여부를 기록했다.
- [ ] 이 문서의 최신 버전과 상태를 갱신했다.

## 11. 관련 문서

- [[EC2 운영 환경변수 및 API 키 관리|EC2-운영-환경변수-및-API-키-관리]]
- [[PostgreSQL RDS·DBeaver SSH 터널 연결|PostgreSQL-RDS-DBeaver-SSH-터널-연결]]
- [[EC2·GitHub Actions 자동배포|AWS-EC2-GitHub-Actions-자동배포]]
