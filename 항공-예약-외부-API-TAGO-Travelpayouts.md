# ✈️ 항공 예약 외부 API (TAGO · Travelpayouts)

> 항공 예약 기능(`/booking/flights`)에 사용하는 외부 API의 발급 절차, 연동 방법, 실측한 데이터 특성을 정리한 문서입니다.
> **실제 API Key와 Secret 값은 본 문서에 작성하지 않습니다.** 전체 API 현황은 [[외부 API 발급 및 관리 현황|All-My-Trips-외부-API-발급-및-관리-현황]]을 참고하세요.

---

<details>
<summary><b>📋 1. 기본 정보</b></summary>

| 항목 | 내용 |
|---|---|
| 프로젝트명 | All My Trips |
| 담당자 | 허민재 |
| 작성일 | 2026-08-07 |
| 적용 기능 | 항공 예약 (`/booking/flights`) |
| 관련 PR | #129 (기능), #135 (배포) |
| 관련 이슈 | #123 |

</details>

---

<details>
<summary><b>🎯 2. 왜 이 조합인가</b></summary>

원래 계획은 **Amadeus Self-Service**였으나 **2026-07-17자로 서비스가 완전히 종료**되어 신규 진입 경로가 사라졌습니다. 기존 키도 비활성화됩니다.

대체 소스를 다시 조사한 결과, 단일 API로는 해결되지 않아 **역할을 나눠** 붙였습니다.

| 소스 | 역할 | 제공 |
|---|---|---|
| TAGO | SCHEDULE — 항공편 목록 | 스케줄 + 공시운임 |
| Travelpayouts | PRICE — 가격 보강 | 실판매가 + 커미션 딥링크 |
| Mock | 영구 폴백 | 개발·장애 대응 |

### 검토했으나 쓸 수 없는 것 (재조사 방지용 기록)

| 대상 | 사유 |
|---|---|
| Amadeus Self-Service | **2026-07-17 완전 종료** |
| Amadeus Enterprise / AQC | 계약 + account manager 필요 |
| Kiwi.com Tequila | 초대제 전환, 신규 self-serve 없음 |
| Duffel | 테스트는 가상 항공사, 프로덕션은 항공사 직접 계약. 국내 LCC 없음 |
| Skyscanner Travel API | 월 트래픽 10만 이상 + 완성된 제품 요구 |
| 네이버항공권 / 항공사 직접 | 공개 API 없음. **크롤링은 ToS 위반이라 검토 대상 아님** |

</details>

---

<details>
<summary><b>🛫 3. TAGO 국내항공운항정보</b></summary>

### 3.1 발급

공공데이터포털 · 국토교통부 · **무료 · 신청 즉시 자동 승인**

👉 https://www.data.go.kr/data/15098526/openapi.do

한 번 신청하면 상세기능 3개를 모두 쓸 수 있습니다.

| 오퍼레이션 | 용도 |
|---|---|
| `GetFlightOpratInfoList` | 항공편 목록 + 공시운임 |
| `GetArprtList` | 공항 목록 (코드 매핑용) |
| `GetAirmanList` | 항공사 목록 |

### 3.2 발급 시 주의사항

> ⚠️ **인증키는 인코딩 키를 그대로 씁니다.**
> 포털이 인코딩/디코딩 두 종류를 주는데, 디코딩 키를 넣으면 키에 든 `+`가 쿼리스트링에서 공백으로 읽혀 인증이 깨집니다. 반대로 인코딩 키를 `UriComponentsBuilder`에 태우면 `%2F`가 `%252F`가 되어 400이 납니다.
> → 코드에서는 `URI.create(문자열)`로 **이미 인코딩된 것으로 취급**합니다.

- 신청 직후 키가 서버에 반영되기까지 **1~2시간** 걸릴 수 있습니다. 바로 안 되더라도 키가 잘못된 게 아닐 수 있습니다.
- End Point는 `DmstcFlightNvgInfo`입니다. (`DmstcFlightNvgtInfoService` 아님)
- 오퍼레이션명은 전부 **대문자 G**로 시작합니다.

### 3.3 제한

| 항목 | 값 |
|---|---|
| 일일 호출 | 10,000건 (개발계정) |
| 초당 트랜잭션 | 30 TPS |
| 최대 메시지 | 4,000 byte |

국내선 스케줄은 하루 단위로 거의 바뀌지 않아 **`flightSearch` 캐시 TTL을 6시간**으로 두었습니다. 캐시가 없으면 개발 중에 한도가 금방 소진됩니다.

### 3.4 데이터 특성 (실측)

`GMP→CJU` 115편 기준으로 확인한 내용입니다. 문서만 봐서는 알 수 없던 것들이라 기록해 둡니다.

- **공항 코드가 IATA가 아닙니다.** `NAA` + ICAO 형식 (제주 `NAARKPC`, 김포 `NAARKSS`). 15개를 `DomesticAirport` enum으로 고정했습니다.
- **편명 체계가 섞여 있습니다.** 대부분 IATA(`7C101`, `OZ8901`)인데 **대한항공만 ICAO**(`KAL1007`)로 옵니다. 앞 2자를 자르면 `KA`(캐세이드래곤)가 되므로 `DomesticCarrier`로 IATA 정규화가 필요합니다.
- **같은 편명이 하루에 두 번 뜹니다.** (`OZ8963` 15:05/15:10) 식별자에 출발 시각을 넣지 않으면 화면 선택이 깨집니다.
- **운임을 0으로 주는 편이 있습니다.** 115편 중 10편. 0원이 아니라 정보가 없는 것이라 `운임 미제공`으로 별도 처리합니다.
- **인천발 제주는 하루 1편**입니다. 국내선 제주 노선의 주력은 김포(118편)입니다.
- `_type=json`을 무시하고 XML 오류 응답이 오는 경우가 있어 양쪽을 모두 처리합니다.

</details>

---

<details>
<summary><b>💰 4. Travelpayouts (Aviasales)</b></summary>

### 4.1 발급

어필리에이트 네트워크로, **가입이 곧 제휴 신청이고 API는 무료**입니다. 수익은 커미션에서 발생하므로 우리가 비용을 내지 않습니다.

👉 https://www.travelpayouts.com → Aviasales 프로그램 → Tools → API

| 항목 | 값 |
|---|---|
| Reward rate | 1.1~1.3% |
| Cookie lifetime | 30일 |
| 발급 항목 | API token, My Partner ID(= marker) |

**Project를 먼저 만들어야 Tools가 열립니다.** 등록 사이트로 `allmytrip.click`을 사용했습니다.

### 4.2 두 API를 구분해야 합니다

| API | 조건 | 사용 |
|---|---|---|
| **Flight Data API** | 가입만 하면 됨 | ✅ 우리가 쓰는 것 |
| Flights Search API | 웹사이트 등록 + **Buy 링크 전환율 9% 이상** | ❌ 불필요 |

실시간 검색 API는 문턱이 있지만, 목록은 TAGO가 만들므로 쓰지 않습니다.

### 4.3 성격 — 캐시 데이터입니다

실시간 재고 조회가 아니라 **"최근 이 가격에 팔린 적이 있다"** 는 정보입니다. 날짜별로 가장 싼 것 위주로 소수만 돌아옵니다.

실측 결과 `GMP→CJU` 특정 날짜에 **TAGO 115편 중 1편만 매칭**되었습니다(약 1%). `ICN→CJU`, `CJU→GMP`는 0건입니다.

> **이걸로 항공편 목록을 만들 수 없습니다.** 목록은 TAGO가 만들고, 이쪽은 가격 힌트로만 씁니다.

### 4.4 가격 차이 — 설계에 영향을 준 사실

```
TAGO 공시운임      61,900원
Travelpayouts      25,571 ~ 36,643원
```

**공시운임이 실판매가의 약 2배입니다.** 그래서 화면에 `공시운임` 라벨과 "실제 판매가는 더 낮을 수 있어요" 문구를 항상 노출합니다.

이 때문에 **커버리지 임계값(기본 50%)** 을 두었습니다. 매칭률이 1%인데 그 1편만 실판매가로 바꾸면, 실제로 싸서가 아니라 캐시에 우연히 들어있어서 추천 1위와 최저가 배지를 가져갑니다. 임계값 미달이면 가격은 공시운임으로 유지하고 딥링크만 가져다 씁니다.

</details>

---

<details>
<summary><b>⚙️ 5. 환경 변수 및 배포 설정</b></summary>

### 5.1 변수

```dotenv
TAGO_SERVICE_KEY=          # 포털의 인코딩 키를 그대로
TRAVELPAYOUTS_TOKEN=       # Tools > API의 API token
TRAVELPAYOUTS_MARKER=      # 같은 화면의 My Partner ID
```

### 5.2 없을 때의 동작

| 변수 | 미설정 시 |
|---|---|
| `TAGO_SERVICE_KEY` | Mock 폴백. **`prod`에서는 예외 발생** |
| `TRAVELPAYOUTS_TOKEN` | 전부 공시운임, 커미션 딥링크 없음 |
| `TRAVELPAYOUTS_MARKER` | 딥링크는 만들되 커미션 미추적 |

> **`prod`에서 `TAGO_SERVICE_KEY`는 사실상 필수입니다.**
> 없으면 Mock 샘플 운임이 응답에 섞이는데, 그 경우 의도적으로 예외를 던지도록 했습니다. 가짜 운임을 보고 사용자가 예약 사이트로 나가면 그 손해는 되돌릴 수 없어서, 조용히 나가는 것보다 500이 낫다는 판단입니다.
> 단, 이건 **검색 요청 시점**에 발생합니다. 앱 기동 자체는 변수 없이도 정상입니다.

### 5.3 EC2 적용

환경 파일에 추가한 뒤 서비스를 재시작합니다.

```bash
sudo vi /opt/all-my-trips/shared/app.env
# TAGO_SERVICE_KEY / TRAVELPAYOUTS_TOKEN / TRAVELPAYOUTS_MARKER 추가

sudo systemctl restart all-my-trips
sudo systemctl status all-my-trips
```

권한은 기존과 동일하게 유지합니다 (`root:amtapp`, `640`).

### 5.4 로컬 실행

```powershell
$env:TAGO_SERVICE_KEY="..."; $env:TRAVELPAYOUTS_TOKEN="..."; $env:TRAVELPAYOUTS_MARKER="..."
./gradlew bootRun --args="--spring.profiles.active=local"
```

</details>

---

<details>
<summary><b>🧪 6. 연동 확인 방법</b></summary>

```bash
curl "http://localhost:8080/api/v1/flights/search?origin=GMP&destination=CJU&date=2026-09-01&adults=2"
```

`meta` 필드로 판정합니다.

| 확인 | 정상 |
|---|---|
| `meta.scheduleProvider` | `tago` (키 미적용 시 `mock`) |
| `meta.totalCount` | 100편 내외 (Mock은 3편) |
| `meta.priceProvider` | `travelpayouts` |
| `meta.matchedPriceCount` | 0~1 (커버리지 낮음이 정상) |
| 카드 `priceSourceLabel` | `공시운임` 또는 `운임 미제공` |

**로그에서 볼 것**

| 로그 | 의미 |
|---|---|
| `가격 커버리지 부족으로 공시운임을 유지합니다` | 정상 (예상된 동작) |
| `TAGO가 XML을 반환했습니다` | 인증키 문제 — `resultMsg` 확인 |
| `TAGO 오류 응답 resultCode=` | 파라미터 문제 |

</details>

---

<details>
<summary><b>✅ 7. 연동 결과</b></summary>

✅ TAGO 발급 및 실연동 (GMP→CJU 115편 수신)

✅ Travelpayouts 발급 및 실연동 (커미션 딥링크 포함)

✅ 공항 코드 15개 매핑 고정

✅ 가격 출처 표시 및 커버리지 임계값 적용

✅ 실제 응답 픽스처 기반 파싱 회귀 테스트

⬜ 딥링크 템플릿 검증 — 항공사 예약 페이지 URL이 미검증 추측값 (이슈 #132)

⬜ 추천순 일정 적합도 연동 (이슈 #133)

</details>

---

<details>
<summary><b>🔒 8. 보안 관리</b></summary>

- 두 키 모두 **환경 변수로만** 관리하며 저장소에 커밋하지 않습니다.
- `application.properties`에는 `${TAGO_SERVICE_KEY:}` 형태의 참조만 두고 기본값을 비워둡니다.
- **프론트에서 직접 호출하지 않습니다.** 서버가 대신 호출하며, 브라우저에 키가 노출되지 않습니다.
- 캐리어별 예약 URL은 `deeplink-templates.yml`로 외부화해 코드 수정 없이 갱신합니다.
- 어필리에이트 승인 후 `FLIGHT_AFFILIATE_ID`만 주입하면 트래킹 파라미터가 자동으로 붙습니다.

</details>

---
