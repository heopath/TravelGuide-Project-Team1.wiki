# 🔐 All My Trips 외부 API 발급 및 관리 현황

> 본 문서는 All My Trips 프로젝트에서 사용하는 외부 API의 발급 상태와 보안 설정, 테스트 결과를 관리하기 위한 문서입니다.  
> **실제 API Key와 Secret 값은 절대로 이 문서에 작성하지 않습니다.**

---

## 1. 담당자 정보

| 항목 | 내용 |
|---|---|
| 담당자 | 홍유원, 한성주 |
| 담당 업무 | 외부 API 발급 및 보안 설정 |
| 관리 대상 | Gemini, Google Maps, TourAPI, PortOne |
| 작성일 | 2026-07-24 |
| 최종 수정일 | 2026-07-24 |

---

## 2. 전체 API 발급 현황

| API | 발급 상태 | 키 별칭 | 마지막 4자리 | 제한 설정 | 호출 테스트 |
|---|---|---|---|---|---|
| Gemini API | ⬜ 미발급 | - | - | ⬜ 미완료 | ⬜ 미완료 |
| Google Maps Browser Key | ⬜ 미발급 | - | - | ⬜ 미완료 | ⬜ 미완료 |
| Google Maps Server Key | ⬜ 미발급 | - | - | ⬜ 미완료 | ⬜ 미완료 |
| TourAPI | ⬜ 미발급 | - | - | ⬜ 미완료 | ⬜ 미완료 |
| PortOne Store ID | ⬜ 미발급 | - | - | 해당 없음 | ⬜ 미완료 |
| PortOne Channel Key | ⬜ 미발급 | - | - | 해당 없음 | ⬜ 미완료 |
| PortOne V2 API Secret | ⬜ 미발급 | - | - | ⬜ 서버 전용 | ⬜ 미완료 |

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


---


# [Google Maps Platform API 발급 및 연동 테스트 보고서]

## 1. 기본 정보

| 항목 | 내용 |
|---|---|
| 프로젝트명 | All My Trips |
| 담당 업무 | Google Maps Platform API 발급, 보안 설정 및 연동 테스트 |
| 담당자 | 홍유원 |
| 작업일 | 2026-07-24 |
| Google Cloud 프로젝트명 | `all-my-trips` |
| 개발 환경 | Java 21, Spring Boot 4.0.7, Thymeleaf, IntelliJ IDEA |
| 테스트 주소 | `http://localhost:8080/map-test` |


## 2. 작업 목적

All My Trips 여행 가이드 웹사이트에서 다음 기능을 구현하기 위해 Google Maps Platform을 설정하고 연동 테스트를 진행했다.

- 웹페이지에 Google 지도 표시
- 식당명, 관광지명, 건물명 검색
- 검색된 장소의 주소와 평점 확인
- 사용자가 출발지와 도착지를 직접 선택
- 두 장소 사이의 이동 거리 및 예상 시간 계산
- 도보, 자동차, 대중교통별 경로 비교
- 계산된 경로를 지도 위에 시각적으로 표시

본 테스트는 단순히 API 키 발급 여부만 확인하는 것이 아니라, 실제 Spring Boot 프로젝트에서 각 API가 정상적으로 호출되는지 검증하는 것을 목적으로 한다.

## 3. 활성화한 API

- [x] Maps JavaScript API
- [x] Places API (New)
- [x] Routes API

| API | 사용 목적 |
|---|---|
| Maps JavaScript API | 브라우저에서 지도, 마커 및 경로 표시 |
| Places API (New) | 식당, 관광지, 건물 등의 장소 검색 |
| Routes API | 출발지와 도착지 사이의 이동 거리와 예상 시간 계산 |

프로젝트 업무지시서에서는 지도 표시, 장소 검색, 거리 및 동선 계산을 위해 위 세 가지 API를 활성화하도록 지정하고 있다. :contentReference[oaicite:0]{index=0}


## 4. API 키 발급 및 분리

Google Maps API 키는 사용 위치와 보안 수준에 따라 Browser Key와 Server Key로 분리했다.

### 4.1 Browser Key

| 항목 | 내용 |
|---|---|
| 키 별칭 | `all-my-trips-maps-browser-dev-ywhong` |
| 환경 변수 | `GOOGLE_MAPS_BROWSER_KEY` |
| 사용 위치 | HTML 및 JavaScript |
| 사용 기능 | 지도 표시, 마커 표시, 경로선 표시 |
| 발급 상태 | ✅ 완료 |

#### 애플리케이션 제한

```text
http://localhost:8080/*
http://127.0.0.1:8080/*


## 5. Server API 발급 및 연동 테스트

### 5.1 Server Key 발급

Routes API와 Places API REST 요청을 처리하기 위해 Google Cloud Console에서 별도의 Server Key를 발급하였다.

| 항목 | 내용 |
|---|---|
| 키 이름 | all-my-trips-maps-server-dev-ywhong |
| 사용 위치 | Spring Boot Backend |
| 환경 변수 | GOOGLE_MAPS_SERVER_KEY |
| 허용 API | Places API (New), Routes API |
| 상태 | ✅ 발급 완료 |

Server Key는 브라우저에서 직접 호출하지 않고 Spring Boot 서버 내부에서만 사용하도록 구성하였다.


### 5.2 Spring Boot 연동

Server Key는 IntelliJ 실행 환경(Environment Variables)에 등록하여 애플리케이션 실행 시 자동으로 주입되도록 설정하였다.

```properties
external.google.maps.server-key=${GOOGLE_MAPS_SERVER_KEY}
```

실제 API Key는 소스코드에 저장하지 않고 환경 변수 방식으로 관리하여 보안을 유지하였다.


### 5.3 Server API 호출 테스트

Spring Boot Controller에서 Google Places API와 Routes API를 호출하여 정상적으로 응답이 수신되는지 확인하였다.

#### 테스트 항목

- Places API REST 호출
- Routes API REST 호출
- JSON 응답 수신 확인
- HTTP 200 OK 응답 확인
- Spring Boot ↔ Google Maps Platform 통신 확인

#### 테스트 결과

| 테스트 | 결과 |
|---|---|
| Places API 호출 | ✅ 성공 |
| Routes API 호출 | ✅ 성공 |
| JSON 응답 수신 | ✅ 성공 |
| Spring Boot 연동 | ✅ 성공 |


### 5.4 오류 및 해결

#### 발생 오류

```text
Could not resolve placeholder 'GOOGLE_MAPS_BROWSER_KEY'
```

#### 원인

환경 변수 이름을 API Key 값으로 잘못 입력하여 Spring Boot가 환경 변수를 찾지 못하였다.

#### 해결

Environment Variables를 아래와 같이 수정하였다.

```text
GOOGLE_MAPS_BROWSER_KEY=Browser Key
GOOGLE_MAPS_SERVER_KEY=Server Key
```

수정 후 Spring Boot가 정상적으로 실행되었으며 Google Maps API 호출도 정상적으로 수행되었다.


### 5.5 최종 확인

- ✅ Browser Key 발급 완료
- ✅ Server Key 발급 완료
- ✅ 환경 변수 등록 완료
- ✅ Spring Boot 연동 완료
- ✅ Places API 호출 성공
- ✅ Routes API 호출 성공
- ✅ REST 통신 성공
- ✅ JSON 응답 확인
- ✅ 지도 기능 정상 동작