# 🔐 All My Trips 외부 API 발급 및 관리 현황

> EC2에 환경변수를 추가·확인·교체하는 운영 절차는 [[EC2 운영 환경변수 및 API 키 관리|EC2-운영-환경변수-및-API-키-관리]]를 따릅니다.

> 본 문서는 All My Trips 프로젝트에서 사용하는 외부 API의 발급 상태, 보안 설정 및 테스트 결과를 관리하기 위한 문서입니다.  
> **실제 API Key와 Secret 값은 절대로 본 문서, GitHub, Notion 또는 메신저에 작성하지 않습니다.**

---

## 1. 담당자 정보

| 항목 | 내용 |
|---|---|
| 담당자 | 홍유원, 한성주 |
| 담당 업무 | 외부 API 발급, 보안 설정 및 연동 테스트 |
| 관리 대상 | Gemini API, Google Maps Platform, TourAPI, PortOne |
| 작성일 | 2026-07-24 |
| 최종 수정일 | 2026-07-24 |

---

## 2. 전체 API 발급 현황

| API | 발급 상태 | 키 별칭 | 마지막 4자리 | 제한 설정 | 호출 테스트 |
|---|---|---|---|---|---|
| Gemini API | ✅ 발급 완료 | `all-my-trips-gemini-dev-hans` | 별도기록 | ✅ 완료 | ✅ 성공  |
| Google Maps Browser Key | ✅ 발급 완료 | `all-my-trips-maps-browser-dev-ywhong` | 별도 기록 | ✅ 완료 | ✅ 성공 |
| Google Maps Server Key | ✅ 발급 완료 | `all-my-trips-maps-server-dev-ywhong` | 별도 기록 | ✅ 완료 | ✅ 성공 |
| TourAPI | ✅ 발급 완료 | `TOUR_API_SERVICE_KEY` | 별도 기록 | ✅ 완료 | ✅ 성공 |
| Toss Payments API 개별 연동 키 연동 | ✅ 발급 완료(클라이언트 키)
| TAGO 국내항공운항정보 | ✅ 발급 완료 | `TAGO_SERVICE_KEY` | 별도 기록 | 일 10,000건(개발계정) | ✅ 성공 |
| Travelpayouts (Aviasales) | ✅ 발급 완료 | `TRAVELPAYOUTS_TOKEN` | 별도 기록 | 심사 없음 | ✅ 성공 |

> TAGO·Travelpayouts는 항공 예약 기능 개발 중 별도 발급한 API입니다. 담당 허민재.
> 발급 절차·연동 방법·데이터 특성은 [[항공 예약 외부 API (TAGO·Travelpayouts)|항공-예약-외부-API-TAGO-Travelpayouts]] 문서를 참고하세요.

> API Key의 마지막 4자리는 필요한 경우에만 별도의 보안 관리 문서에 기록합니다.  
> 전체 API Key와 Secret 값은 공유 문서에 작성하지 않습니다.

---

## 3. 환경 변수 목록

```properties
GEMINI_API_KEY=
GOOGLE_MAPS_BROWSER_KEY=
GOOGLE_MAPS_SERVER_KEY=
TOUR_API_SERVICE_KEY=
PORTONE_STORE_ID=
PORTONE_CHANNEL_KEY=
PORTONE_API_SECRET=
TAGO_SERVICE_KEY=
TRAVELPAYOUTS_TOKEN=
TRAVELPAYOUTS_MARKER=
```

> 위 환경 변수 목록에는 실제 값을 작성하지 않습니다.  
> 실제 값은 각 개발자의 로컬 실행 환경 또는 배포 서버의 환경 변수로 관리합니다.

---

## 4. 공통 보안 관리 원칙

- 실제 API Key를 GitHub에 커밋하지 않습니다.
- 실제 API Key를 `application.properties` 또는 `application.yml`에 직접 작성하지 않습니다.
- 실제 API Key를 HTML 또는 JavaScript에 하드코딩하지 않습니다.
- 실제 API Key를 Notion, 카카오톡, Slack 등의 공유 공간에 작성하지 않습니다.
- 개발용 Key와 배포용 Key를 분리합니다.
- Browser Key와 Server Key를 용도에 따라 분리합니다.
- API Key마다 사용할 수 있는 API를 제한합니다.
- Browser Key에는 허용 웹사이트 제한을 적용합니다.
- Server Key는 운영 환경에서 배포 서버의 고정 IP 제한을 적용합니다.
- 문서에는 Key 별칭, 마지막 4자리, 제한 설정 여부 및 테스트 결과만 기록합니다.

---

# 🤖 Google Gemini API 및 Spring AI 연동 테스트 보고서

---

<details>
<summary><b>📋 1. 기본 정보</b></summary>

| 항목 | 내용 |   
|---|---|   
| 프로젝트명 | All My Trips |   
| 담당 업무 | Google Gemini API 및 Spring AI 연동 테스트 |   
| 담당자 | 한성주 |   
| 작업일 | 2026-07-27 |   
| 개발 환경 | Java 21, Spring Boot 4.0.7, Spring AI 2.0.0, IntelliJ IDEA |   
| 테스트 방식 | Spring Boot 서버 실행 후 REST API 호출 |   
| 서버 주소 | `http://localhost:8080` |   
| 최종 결과 | 주요 AI 기능 테스트 완료 |

</details>

---

<details>
<summary><b>🎯 2. 작업 목적</b></summary>

All My Trips 프로젝트에 Google Gemini API와 Spring AI를 연동하고, 다음 기능이 정상적으로 동작하는지 확인했습니다.

- 텍스트 질문에 대한 AI 응답
- 한국어 질문에 대한 AI 응답
- 이미지 입력 분석
- Embedding 벡터 생성
- Spring AI 2.0.0 Embedding 모델 호환성 확인
- Google AI Studio 사용량 화면 확인
</details>

---

<details>
<summary><b>🛠️ 3. 사용 기술 및 모델</b></summary>

| 항목 | 내용 |
|---|---|
| AI 플랫폼 | Google Gemini API |
| Spring AI 버전 | `2.0.0` |
| Chat 모델 | `gemini-3.1-flash-lite` |
| Embedding 모델 | `gemini-embedding-2` |
| 인증 방식 | `GEMINI_API_KEY` 환경 변수 |
| 실행 프로필 | `ai` |

API 키는 소스 코드나 GitHub에 직접 작성하지 않고 IntelliJ 실행 환경 변수로 관리했습니다.

GEMINI_API_KEY=실제 API 키
</details>

---

<details>
<summary><b>🧪 4. 테스트 결과</b></summary>

테스트 항목 | 결과
-- | --
텍스트 질문 응답 | ✅ 성공
한국어 질문 응답 | ✅ 성공
이미지 분석 | ✅ 성공
Embedding 벡터 생성 | ✅ 성공
Embedding 벡터 차원 확인 | ✅ 성공
Spring AI 2.0.0 호환성 | ✅ 성공
AI Studio 사용량 확인 | ✅ 완료
API 키 제한 설정 | ✅ 완료
</details>

---

<details>
<summary><b>🔌 5. 테스트 API</b></summary>

GET  /api/ai-test/text   
GET  /api/ai-test/korean    
POST /api/ai-test/image   
GET  /api/ai-test/embedding

</details>

---

<details>
<summary><b>✅ 6. 최종 결과</b></summary>  
Google Gemini API와 Spring AI 2.0.0을 Spring Boot 프로젝트에 연동했습니다.   
텍스트 응답, 한국어 응답, 이미지 분석, Embedding 벡터 생성 테스트를 모두 완료했으며, API 키 제한과 보안 설정도 적용했습니다.
</details>

---

# 🗺️ Google Maps Platform API 발급 및 연동 테스트 보고서

<details>
<summary><b>📋 1. 기본 정보</b></summary>

| 항목 | 내용 |
|---|---|
| 프로젝트명 | All My Trips |
| 담당 업무 | Google Maps Platform API 발급, 보안 설정 및 연동 테스트 |
| 담당자 | 홍유원 |
| 작업일 | 2026-07-24 |
| Google Cloud 프로젝트명 | `all-my-trips` |
| 개발 환경 | Java 21, Spring Boot 4.0.7, Thymeleaf, IntelliJ IDEA |
| 테스트 주소 | `http://localhost:8080/map-test` |
| 최종 결과 | ✅ 발급 및 테스트 완료 |

</details>

---

<details>
<summary><b>🎯 2. 작업 목적</b></summary>

All My Trips 여행 가이드 웹사이트에서 지도와 장소 정보를 제공하기 위해 Google Maps Platform을 설정하고 Spring Boot 프로젝트와 연동하였습니다.

주요 작업 목적은 다음과 같습니다.

- 웹페이지에 Google 지도 표시
- 식당명, 관광지명, 건물명 검색
- 검색된 장소의 주소, 평점 및 위치 정보 확인
- 사용자가 검색 결과에서 출발지와 도착지를 직접 선택
- 두 장소 사이의 이동 거리 및 예상 시간 계산
- 도보, 자동차, 대중교통별 이동 경로 비교
- 계산된 경로를 지도 위에 시각적으로 표시
- Browser Key와 Server Key를 분리하여 보안 수준 강화
- Spring Boot 서버에서 Places API와 Routes API의 REST 호출 검증

본 테스트는 단순히 API Key 발급 여부만 확인하는 것이 아니라, 실제 Spring Boot 프로젝트에서 각 API 요청이 정상적으로 처리되는지 확인하는 것을 목적으로 진행하였습니다.

</details>

---

<details>
<summary><b>🛠️ 3. 활성화한 API</b></summary>

- [x] Maps JavaScript API
- [x] Places API (New)
- [x] Routes API

| API | 사용 위치 | 사용 목적 | 테스트 결과 |
|---|---|---|---|
| Maps JavaScript API | 브라우저 | 지도, 마커 및 경로선 표시 | ✅ 성공 |
| Places API (New) | Spring Boot 서버 | 식당, 관광지, 건물 등의 장소 검색 | ✅ 성공 |
| Routes API | Spring Boot 서버 | 출발지와 도착지 사이의 이동 거리 및 예상 시간 계산 | ✅ 성공 |

</details>

---

<details>
<summary><b>🛠️ 4. API Key 발급 및 분리</b></summary>

Google Maps API Key는 사용 위치와 보안 수준에 따라 Browser Key와 Server Key로 분리하였습니다.

<details>
<summary><b>1️⃣ 4.1 Browser Key 발급</b></summary>  

| 항목 | 내용 |
|---|---|
| Key 별칭 | `all-my-trips-maps-browser-dev-ywhong` |
| 환경 변수 | `GOOGLE_MAPS_BROWSER_KEY` |
| 사용 위치 | HTML 및 JavaScript |
| 사용 기능 | 지도 표시, 마커 표시, 경로선 표시 |
| 발급 상태 | ✅ 발급 완료 |
| 연동 테스트 | ✅ 성공 |

#### 허용 API

- Maps JavaScript API
- Places API (New)

#### 애플리케이션 제한

```text
http://localhost:8080/*
http://127.0.0.1:8080/*
```

Browser Key는 브라우저에서 사용되므로 개발자 도구에서 확인될 수 있습니다.

따라서 Key 자체를 숨기는 방식이 아니라, 허용된 웹사이트와 사용할 수 있는 API를 제한하는 방식으로 보안을 적용하였습니다.

</details>

---

<details>
<summary><b>2️⃣ 4.2 Server Key 발급</b></summary>


| 항목 | 내용 |
|---|---|
| Key 별칭 | `all-my-trips-maps-server-dev-ywhong` |
| 환경 변수 | `GOOGLE_MAPS_SERVER_KEY` |
| 사용 위치 | Spring Boot Backend |
| 사용 기능 | Places API 및 Routes API REST 요청 |
| 발급 상태 | ✅ 발급 완료 |
| 연동 테스트 | ✅ 성공 |

#### 허용 API

- Places API (New)
- Routes API

#### 애플리케이션 제한

```text
개발 환경: 별도 개발용 Key 사용
운영 환경: 배포 서버의 고정 IP 제한 적용 예정
```

Server Key는 HTML 또는 JavaScript에 전달하지 않고 Spring Boot 서버 내부에서만 사용하도록 구성하였습니다.

</details>

</details>

---

<details>
<summary><b> ⚙️5. Spring Boot 환경 설정</b></summary> 

<details>
<summary><b> 1️⃣ 5.1 `application.properties`</b></summary> 

```properties
external.google.maps.browser-key=${GOOGLE_MAPS_BROWSER_KEY}
external.google.maps.server-key=${GOOGLE_MAPS_SERVER_KEY}
```

실제 API Key 값을 설정 파일에 직접 작성하지 않고, 환경 변수를 통해 주입하도록 구성하였습니다.

</details>

---

<details>
<summary><b>2️⃣ 5.2 IntelliJ 환경 변수</b></summary>

환경 변수는 다음 위치에서 등록하였습니다.

```text
Run
→ Edit Configurations
→ Environment variables
```

등록한 환경 변수는 다음과 같습니다.

```text
GOOGLE_MAPS_BROWSER_KEY=브라우저용 실제 Key
GOOGLE_MAPS_SERVER_KEY=서버용 실제 Key
```

> 실제 Key 값은 본 문서에 작성하지 않습니다.

</details>

---

<details>
<summary><b>3️⃣ 5.3 보안 관리 방식</b></summary>

- 실제 Key를 `application.properties`에 직접 작성하지 않음
- 실제 Key를 HTML 또는 JavaScript에 하드코딩하지 않음
- 실제 Key를 GitHub에 커밋하지 않음
- 실제 Key를 Markdown 문서에 작성하지 않음
- Browser Key와 Server Key를 서로 다른 환경 변수로 관리
- 문서에는 Key 별칭과 사용 목적만 기록
- Server Key는 Spring Boot 서버 내부에서만 사용

</details>
</details>

---

<details>
<summary><b>🧪 6. Server API 발급 및 연동 테스트</b></summary>

<details>
<summary><b>1️⃣ 6.1 Server API 구성</b></summary>

Spring Boot 서버에서 다음 Google Maps API를 REST 방식으로 호출하도록 구성하였습니다.

| API | 요청 목적 | 결과 |
|---|---|---|
| Places API (New) | 장소명 검색 및 장소 정보 조회 | ✅ 성공 |
| Routes API | 교통수단별 경로, 거리 및 예상 시간 계산 | ✅ 성공 |

Server API 요청에는 `GOOGLE_MAPS_SERVER_KEY` 환경 변수에 등록된 Server Key를 사용하였습니다.

</details>

---

<details>
<summary><b>2️⃣ 6.2 Server API 요청 흐름</b></summary>


```text
사용자가 장소명을 입력한다.
        ↓
브라우저가 Spring Boot Controller로 요청한다.
        ↓
Spring Boot가 Google Places API를 호출한다.
        ↓
장소 검색 결과를 JSON으로 수신한다.
        ↓
사용자가 출발지와 도착지를 선택한다.
        ↓
Spring Boot가 Google Routes API를 호출한다.
        ↓
거리, 시간 및 경로 정보를 JSON으로 수신한다.
        ↓
브라우저 화면과 지도에 결과를 표시한다.
```

</details>

---

<details>
<summary><b>3️⃣ 6.3 Server API 테스트 항목</b></summary>

- Places API REST 요청
- Routes API REST 요청
- Server Key 정상 인식
- Spring Boot와 Google Maps Platform 통신
- HTTP 성공 응답 확인
- JSON 응답 수신 확인
- 장소 좌표 수신 확인
- 이동 거리 및 예상 시간 수신 확인
- Encoded Polyline 수신 확인
- 서버 응답을 브라우저 화면에 출력

</details>

---

<details>
<summary><b>4️⃣ 6.4 Server API 테스트 결과</b></summary>

| 테스트 항목 | 결과 |
|---|---|
| Server Key 발급 | ✅ 완료 |
| IntelliJ 환경 변수 등록 | ✅ 완료 |
| Spring Boot Server Key 주입 | ✅ 성공 |
| Places API REST 호출 | ✅ 성공 |
| Routes API REST 호출 | ✅ 성공 |
| HTTP 정상 응답 | ✅ 성공 |
| JSON 응답 수신 | ✅ 성공 |
| 장소 좌표 수신 | ✅ 성공 |
| 거리 및 예상 시간 수신 | ✅ 성공 |
| Encoded Polyline 수신 | ✅ 성공 |
| Spring Boot 연동 | ✅ 성공 |

</details>

</details>

---

<details>
<summary><b>🧩 7. 테스트 화면 구성</b></summary>

테스트 페이지에는 다음 기능을 하나의 화면에 구성하였습니다.

```text
1. Google 지도 표시
2. 출발지 장소명 검색
3. 출발지 검색 결과 확인 및 선택
4. 도착지 장소명 검색
5. 도착지 검색 결과 확인 및 선택
6. 도보 경로 계산
7. 자동차 경로 계산
8. 대중교통 경로 계산
9. 이동 거리 및 예상 시간 출력
10. 계산된 경로를 지도에 표시
```

사용자는 위도와 경도를 직접 입력하지 않고, 실제 서비스 이용 방식과 동일하게 식당명, 관광지명 또는 건물명을 검색하여 장소를 선택하도록 구현하였습니다.

</details>

---

<details>
<summary><b>🔌 8. 기능 테스트 결과</b></summary>

<details>
<summary><b>1️⃣ 8.1 지도 표시 테스트</b></summary>

| 항목 | 내용 |
|---|---|
| 사용 API | Maps JavaScript API |
| 사용 Key | Browser Key |
| 테스트 결과 | ✅ 성공 |

#### 확인 내용

- Google 지도 정상 출력
- 지도 확대 및 축소 정상 작동
- 선택한 장소로 지도 중심 이동
- 출발지와 도착지 마커 표시
- 경로 계산 후 지도에 경로선 표시

#### 결과

Google 지도가 정상적으로 출력되었으며 지도 이동, 확대, 축소, 마커 표시 및 경로선 표시 기능이 정상적으로 작동하였습니다.

</details>

---

<details>
<summary><b>2️⃣ 8.2 장소 검색 테스트</b></summary>

| 항목 | 내용 |
|---|---|
| 사용 API | Places API (New) |
| 사용 Key | Server Key |
| 테스트 결과 | ✅ 성공 |

#### 테스트 흐름

```text
건물명·식당명·관광지명을 입력한다.
        ↓
Spring Boot 서버로 검색 요청을 전달한다.
        ↓
Spring Boot가 Places API를 호출한다.
        ↓
검색 결과 목록을 화면에 표시한다.
        ↓
사용자가 장소명과 주소를 확인한다.
        ↓
출발지 또는 도착지로 선택한다.
```

#### 확인한 장소 정보

- 장소 ID
- 장소명
- 전체 주소
- 간단 주소
- 위도
- 경도
- 평점
- 리뷰 수
- 장소 유형
- Google Maps 링크

#### 테스트 예시

```text
출발지 검색어: 서울역
도착지 검색어: 경복궁
```

#### 결과

장소 검색 결과가 정상적으로 출력되었으며, 사용자가 장소명과 주소를 확인한 뒤 정확한 장소를 선택할 수 있었습니다.

선택된 장소의 위도와 경도가 정상적으로 수신되었으며, 지도 이동 및 마커 표시도 정상적으로 작동하였습니다.

</details>

---

<details>
<summary><b>3️⃣ 8.3 경로 계산 테스트</b></summary>

| 항목 | 내용 |
|---|---|
| 사용 API | Routes API |
| 사용 Key | Server Key |
| 테스트 결과 | ✅ 성공 |

#### 테스트 흐름

```text
출발지 장소를 검색하고 선택한다.
        ↓
도착지 장소를 검색하고 선택한다.
        ↓
선택한 두 장소의 좌표를 Spring Boot로 전달한다.
        ↓
Spring Boot가 Routes API를 호출한다.
        ↓
이동수단별 거리와 예상 시간을 수신한다.
        ↓
계산 결과를 화면에 표시한다.
        ↓
선택한 경로를 지도에 표시한다.
```

#### 테스트한 이동수단

- 도보
- 자동차
- 대중교통

#### 확인 내용

- 출발지와 도착지 좌표 전달
- 도보 이동 가능 여부 확인
- 도보 거리 및 예상 시간 계산
- 자동차 거리 및 예상 시간 계산
- 대중교통 거리 및 예상 시간 계산
- 교통수단별 API 응답 확인
- Encoded Polyline 디코딩
- 계산된 경로의 지도 표시

#### 결과

출발지와 도착지를 검색 결과에서 직접 선택한 뒤, 도보·자동차·대중교통별 이동 거리와 예상 시간을 정상적으로 계산하였습니다.

각 교통수단의 결과를 개별적으로 표시하였으며, 사용자가 선택한 경로를 지도에서 확인할 수 있도록 구현하였습니다.

</details>
</details>

---

<details>
<summary><b>🌊 9. 사용자 동작 흐름</b></summary>

```text
사용자가 출발지 건물명을 입력한다.
        ↓
Places API를 통해 검색 결과를 조회한다.
        ↓
사용자가 장소명과 주소를 확인한다.
        ↓
출발지를 선택한다.
        ↓
사용자가 도착지 건물명을 입력한다.
        ↓
Places API를 통해 검색 결과를 조회한다.
        ↓
사용자가 장소명과 주소를 확인한다.
        ↓
도착지를 선택한다.
        ↓
Routes API를 통해 교통수단별 경로를 계산한다.
        ↓
도보·자동차·대중교통별 거리와 시간을 비교한다.
        ↓
선택한 경로를 지도에서 확인한다.
```

</details>

---

<details>
<summary><b>💡 10. 발생 오류 및 해결</b></summary>

<details>
<summary><b>1️⃣ 10.1 환경 변수 인식 오류</b></summary>

#### 오류 내용

```text
Could not resolve placeholder 'GOOGLE_MAPS_BROWSER_KEY'
```

#### 원인

IntelliJ 환경 변수 이름에 Google Cloud의 Key 별칭을 입력하여, Spring Boot가 `GOOGLE_MAPS_BROWSER_KEY` 환경 변수를 찾지 못하였습니다.

#### 해결

환경 변수 이름을 다음과 같이 수정하였습니다.

```text
GOOGLE_MAPS_BROWSER_KEY=Browser Key 실제 값
GOOGLE_MAPS_SERVER_KEY=Server Key 실제 값
```

수정 후 Spring Boot 애플리케이션이 정상적으로 실행되었습니다.

</details>

---

<details>
<summary><b>2️⃣ 10.2 Routes API 권한 오류</b></summary>

#### 오류 내용

```text
403 PERMISSION_DENIED
API_KEY_SERVICE_BLOCKED
Requests to routes.googleapis.com are blocked.
```

#### 원인

Server Key의 API 제한 또는 IntelliJ에 등록된 Server Key 값이 정확하지 않아 Routes API 요청이 차단되었습니다.

#### 해결

- Google Cloud Console에서 Server Key 확인
- Server Key 허용 API에 `Routes API` 적용
- IntelliJ의 `GOOGLE_MAPS_SERVER_KEY` 값 수정
- Spring Boot 애플리케이션 완전 종료
- 애플리케이션 재실행
- 경로 계산 기능 재테스트

수정 후 Routes API REST 요청과 경로 계산 기능이 정상적으로 작동하였습니다.

</details>
</details>

---

<details>
<summary><b>📋 11. 보안 및 비용 관리</b></summary>

<details>
<summary><b>1️⃣ 11.1 보안 설정</b></summary>

- [x] Browser Key와 Server Key 분리
- [x] Browser Key에 HTTP Referrer 제한 적용
- [x] Browser Key에 API 제한 적용
- [x] Server Key에 API 제한 적용
- [x] Server Key를 Spring Boot 내부에서만 사용
- [x] 실제 Key를 소스코드에 작성하지 않음
- [x] 실제 Key를 GitHub에 업로드하지 않음
- [x] 실제 Key를 문서 또는 메신저에 작성하지 않음
- [x] 환경 변수 방식으로 Key 관리
- [x] 개발용 Key와 배포용 Key 분리 예정

</details>

---

<details>
<summary><b>2️⃣ 11.2 비용 및 할당량 확인</b></summary>

- [x] Google Cloud 결제 계정 연결
- [x] 무료 크레딧 상태 확인
- [x] API 요청량 확인
- [x] 할당량 메뉴 확인
- [x] 결제 및 예산 알림 확인
- [x] 사용하지 않는 API 비활성화 여부 확인

</details>
</details>

---

<details>
<summary><b>✅ 12. 완료 기준 확인</b></summary>

| 완료 기준 | 결과 |
|---|---|
| Maps JavaScript API 활성화 | ✅ 완료 |
| Places API (New) 활성화 | ✅ 완료 |
| Routes API 활성화 | ✅ 완료 |
| Browser Key 발급 | ✅ 완료 |
| Server Key 발급 | ✅ 완료 |
| Browser Key와 Server Key 분리 | ✅ 완료 |
| Browser Key에 HTTP Referrer 제한 적용 | ✅ 완료 |
| Browser Key에 API 제한 적용 | ✅ 완료 |
| Server Key에 API 제한 적용 | ✅ 완료 |
| Browser Key 환경 변수 등록 | ✅ 완료 |
| Server Key 환경 변수 등록 | ✅ 완료 |
| Server Key Spring Boot 연동 | ✅ 완료 |
| Places API Server 호출 | ✅ 성공 |
| Routes API Server 호출 | ✅ 성공 |
| 지도 표시 테스트 | ✅ 성공 |
| 장소 검색 테스트 | ✅ 성공 |
| 경로 계산 테스트 | ✅ 성공 |
| 결제 및 예산 알림 확인 | ✅ 완료 |
| 요청량 및 할당량 확인 | ✅ 완료 |

</details>

---

<details>
<summary><b>📊 13. 최종 결과</b></summary>

> Google Maps Platform에서 Maps JavaScript API, Places API (New), Routes API를 활성화하였습니다.

> Browser Key와 Server Key를 각각 발급하고, 사용 위치와 보안 수준에 따라 분리하여 관리하였습니다.

> Browser Key는 허용 웹사이트와 API 제한을 적용하였으며, Server Key는 Places API와 Routes API만 호출할 수 있도록 제한하였습니다.

> Spring Boot 프로젝트에 환경 변수 방식으로 두 Key를 연동하였으며, 실제 Key가 소스코드 또는 GitHub에 노출되지 않도록 구성하였습니다.

> Spring Boot 서버에서 Places API와 Routes API를 REST 방식으로 호출하였으며, HTTP 응답과 JSON 데이터가 정상적으로 수신되는 것을 확인하였습니다.

> 지도 표시, 장소 검색, 출발지·도착지 선택, 도보·자동차·대중교통별 거리 및 예상 시간 계산, 경로 지도 표시 기능을 테스트하였으며 모두 정상적으로 작동함을 확인하였습니다.

</details>

---

<details>
<summary><b>🏁 14. 최종 상태</b></summary>

```text
Google Cloud 프로젝트 생성: 완료
Maps JavaScript API 활성화: 완료
Places API (New) 활성화: 완료
Routes API 활성화: 완료

Browser Key 발급: 완료
Browser Key 제한 설정: 완료
Browser Key 환경 변수 등록: 완료
Browser Key 지도 표시 테스트: 성공

Server Key 발급: 완료
Server Key API 제한: 완료
Server Key 환경 변수 등록: 완료
Server Key Spring Boot 연동: 완료
Places API Server 호출: 성공
Routes API Server 호출: 성공
JSON 응답 수신: 성공

지도 표시 테스트: 성공
장소 검색 테스트: 성공
경로 계산 테스트: 성공

보안 설정 확인: 완료
비용 및 할당량 확인: 완료
Google Maps Platform 최종 검수: 완료
```

</details>

---

# 🗺️ 한국관광공사 TourAPI 발급 및 연동 테스트 보고서

---

<details>
<summary><b>📋 1. 기본 정보</b></summary>  

| 항목 | 내용 |   
|---|---|   
| 프로젝트명 | All My Trips |   
| 담당 업무 | TourAPI 인증키 연동, 원본·정규화 데이터 분리 및 테스트 |   
| 담당자 | 한성주 |  
| 작업일 | 2026-07-27 |   
| 개발 환경 | Java 21, Spring Boot 4.0.7, Gradle 9.5.1, IntelliJ IDEA |   
| 테스트 방식 | PowerShell Gradle 테스트 실행 |   
| 환경 변수 | `TOUR_API_SERVICE_KEY` |   
| 최종 결과 | TourAPI 연결 및 데이터 검증 테스트 성공 |

</details>

---

<details>
<summary><b>🎯 2. 작업 목적</b></summary>  

한국관광공사 TourAPI를 프로젝트에 활용하기 위해 다음 항목을 확인했습니다.

- TourAPI 일반 인증키를 환경 변수로 주입
- TourAPI API 요청 가능 여부 확인
- 지역 코드 및 관광지 데이터 구조 확인
- 수집 데이터 우선순위 정의
- 원본 데이터와 정규화 데이터 분리
- 정규화 데이터의 필수 필드 검증
- API 응답 JSON 구조 검증
- Gradle 테스트 자동화

</details>

---

<details>
<summary><b>🌐 3. TourAPI 관광목적 서비스</b></summary>  

<details>
<summary><b>1️⃣ 3-1. 서비스 정보</b></summary>  

| 항목 | 내용 |   
|---|---|   
| 서비스명 | 한국관광공사 국문관광정보서비스 |   
| 서비스 유형 | REST API |   
| 데이터 형식 | JSON, XML |   
| End Point | `https://apis.data.go.kr/B551011/KorService2` |

TourAPI는 공공데이터포털에서 활용신청 후 발급받은 일반 인증키를 사용합니다.

</details>
</details>

---

<details>
<summary><b>⚙️ 4. 인증키 관리</b></summary>

실제 인증키는 다음 환경 변수로 관리합니다.

- API 설정

TOUR_API_SERVICE_KEY="발급받은_일반_인증키"

MobileOS=ETC
MobileApp=AllMyTrip
_type=json

인증키는 소스 코드와 GitHub에 직접 저장하지 않음

</details>

---

<details>
<summary><b>💻 5. 인증키 URL 인코딩</b></summary>

Java에서는 URLEncoder를 사용하여 일반 인증키를 URL Encoding할 수 있습니다.

String myKey = System.getenv("TOUR_API_SERVICE_KEY");    
String serviceKey = URLEncoder.encode(myKey, StandardCharsets.UTF_8);

</details>

---

<details>
<summary><b>📊 6. 수집 우선순위</b></summary>

TourAPI 데이터는 다음 순서로 수집하도록 기준을 정의했습니다.

순서 | 수집 데이터
-- | --
1 | 지역 코드
2 | 서울·부산·제주 관광지 목록
3 | 관광지 상세 설명, 주소, 좌표, 이미지 URL
4 | 축제 및 숙박 정보

지역 코드와 지역별 관광지 목록을 먼저 확보한 후 상세 정보와 부가 정보를 확장하는 방식입니다.

</details>

---

<details>
<summary><b>🔌 7. 구현 API</b></summary>

기능 | Endpoint
-- | --
지역코드 조회 | GET /api/tour/areas
관광지 검색 | GET /api/tour/places
상세 정보 조회 | GET /api/tour/places/detail
이미지 조회 | GET /api/tour/places/images
축제 조회 | GET /api/tour/festivals
숙박 조회 | GET /api/tour/stays

</details>

---

<details>
<summary><b>🧪 8. 테스트 결과</b></summary>

테스트 항목 | 결과
-- | --
TourAPI 인증키 설정 | ✅ 완료
지역코드 API 호출 | ✅ 성공
JSON 응답 확인 | ✅ 성공
관광지·축제·이미지 데이터 구조 확인 | ✅ 완료
원본 데이터 저장 | ✅ 완료
정규화 데이터 변환 | ✅ 완료
Gradle 테스트 실행 | ✅ 성공

</details>

---

<details>
<summary><b>🗄️ 9. 데이터 저장 위치</b></summary>

docs/dummy-data/tour-api/       
docs/dummy-data/normalized/

원본 데이터와 정규화 데이터를 분리하여 저장했으며, API 응답 구조와 변환 결과를 확인했습니다.

</details>

---

<details>
<summary><b>🗄️ 10. 최종 상태</b></summary>

TourAPI 서비스 정보 확인: 완료   
TourAPI 일반 인증키 발급: 완료   
인증키 환경 변수 등록: 완료    
TourAPI API 연결 테스트: 성공    
JSON 응답 테스트: 성공   
지역 코드 데이터 확인: 성공    
서울·부산·제주 데이터 구조 확인: 성공    
원본 데이터 폴더 분리: 완료    
정규화 데이터 폴더 분리: 완료    
정규화 필수 필드 검증: 성공   
이미지 URL 저장 구조 확인: 성공    
API 키 보안 관리: 완료   
Gradle 테스트 실행: 성공

TourAPI 연동 및 데이터 검증 테스트: 완료

</details>

---

# 💳 Toss Payments 결제 API 연동

<details>
<summary><b>개요</b></summary>

All My Trips 프로젝트는 Toss Payments API를 이용하여 테스트 결제 기능을 구현하였다.

사용자는 결제 버튼을 클릭하면 Toss Payments 결제창이 실행되며,
테스트 카드로 결제를 진행할 수 있다.

</details>

---

<details>
<summary><b>📋 1. 기본 정보</b></summary>

| 항목 | 내용 |
|------|------|
| Framework | Spring Boot 4 |
| Java | Java 21 |
| Template Engine | Thymeleaf |
| Frontend | HTML / JavaScript |
| Payment API | Toss Payments |
| API 방식 | API 개별 연동 |
| 테스트 키 | test_ck / test_sk |

</details>

---

<details>
<summary><b>🛠️ 2. 구현 구조</b></summary>

```
사용자

↓

결제 페이지

↓

결제 버튼 클릭

↓

Toss Payments 결제창

↓

결제 완료

↓

Success URL

↓

Spring Boot 서버

↓

결제 승인 API

↓

DB 저장(예정)
```

</details>

---

<details>
<summary><b>🙏 3. 결제 요청</b></summary>

JavaScript에서 Toss Payments API 개별 연동 키 (클라이언트키)를 이용하여 결제창을 호출한다.

```javascript
const payment = tossPayments.payment({
    customerKey: TossPayments.ANONYMOUS
});

await payment.requestPayment({
    method: "CARD",
    amount: {
        currency: "KRW",
        value: 30000
    },
    orderId: "ORDER_" + Date.now(),
    orderName: "부산 여행 패키지",
    successUrl: ".../payment/success",
    failUrl: ".../payment/fail"
});
```

</details>

---

<details>
<summary><b>✨ 4. 결제 성공</b></summary>

결제가 완료되면 Success URL로 이동하며
다음 정보가 전달된다.

| 파라미터 | 설명 |
|-----------|----------------|
| paymentKey | 결제 고유번호 |
| orderId | 주문번호 |
| amount | 결제금액 |

예시

```
/payment/success
?paymentKey=...
&orderId=...
&amount=30000
```

</details>

---

<details>
<summary><b>😞 5. 결제 실패</b></summary>

결제가 실패하면 Fail URL로 이동한다.

예시

```
/payment/fail
```

</details>

---

<details>
<summary><b>📝 6. 테스트 카드</b></summary>

토스페이먼츠에서 제공하는 테스트 카드번호를 이용하여
실제 결제 없이 테스트를 수행하였다.

</details>

---

<details>
<summary><b>✅ 7.구현 결과</b></summary>

✅ Toss Payments API 개별 연동 키 연동

✅ 결제창 호출 성공

✅ 테스트 결제 성공

✅ Success / Fail 페이지 이동 성공

⬜ 서버 승인 API   <- 여기서부터는 보류

⬜ 결제 내역 DB 저장

⬜ 결제 취소 API

</details>

---
