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