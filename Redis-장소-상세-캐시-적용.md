# Redis 장소 상세 캐시 적용

## 1. 문서 목적

이 문서는 All My Trips 프로젝트에서 Redis 캐시를 적용한 이유와 실제 실행 흐름을 설명한다.
현재 구현 범위, 실행 방법, 확인 방법, 장애 처리와 운영 전 점검사항까지 함께 기록한다.

> 보안 원칙: 실제 RDS 주소, DB 계정·비밀번호, SSH 키와 운영 서버 주소는 이 문서에 기록하지 않는다.

## 2. Redis 캐시를 사용하는 이유

장소 상세 화면은 한 번의 요청으로 다음 데이터를 조합한다.

- `places`: 장소 기본정보
- `place_images`: 장소 이미지 목록
- `place_travel_styles`, `travel_styles`: 장소에 연결된 여행 스타일

인기 장소는 여러 사용자가 반복해서 조회할 가능성이 높다. 모든 요청마다 PostgreSQL에서 같은 데이터를 다시 조회하면 다음 문제가 생긴다.

- 동일한 SQL이 반복 실행된다.
- DB 커넥션과 CPU 사용량이 증가한다.
- RDS 네트워크 왕복 시간이 매 요청에 포함된다.
- 사용자가 많아질수록 상세 API 응답이 느려질 수 있다.

Redis에는 최근 조회 결과를 일정 시간 동안 임시 저장한다. 같은 장소를 다시 조회하면 PostgreSQL 대신 메모리 기반 Redis 결과를 반환할 수 있다.

```text
PostgreSQL = 원본 데이터(Source of Truth)
Redis      = 빠른 조회를 위한 임시 복사본(Cache)
```

Redis 데이터가 사라져도 원본 데이터는 PostgreSQL에 남아 있다.

## 3. 현재 적용 범위

| 구분 | 현재 상태 |
|---|---|
| 캐시 이름 | `placeDetail` |
| 대상 API | `GET /api/places/{placeId}` |
| 캐시 키 | 장소 ID(`placeId`) |
| 저장 내용 | 장소 기본정보, 이미지 목록, 여행 스타일 목록 |
| TTL | 10분 |
| 수정 시 | 해당 장소 캐시 즉시 제거 |
| 삭제 시 | 해당 장소 캐시 즉시 제거 |
| null 값 | 저장하지 않음 |
| Redis 장애 시 | 경고 로그를 남기고 DB 조회 계속 |

다음 기능에는 아직 Redis 캐시가 적용되지 않았다.

- 장소 목록 조회
- 키워드·카테고리·지역·스타일 검색
- 즐겨찾기
- 여행 및 일정 조회
- 테마 여행

검색 결과는 검색어와 필터 조합이 많고 데이터 갱신 범위가 넓기 때문에 현재 단계에서는 캐시 대상에서 제외했다.

## 4. 관련 코드 위치

| 역할 | 파일 |
|---|---|
| Redis·캐시 의존성 | `build.gradle` |
| 캐시 활성화와 장애 처리 | `src/main/java/.../global/config/CacheConfig.java` |
| 캐시 조회·제거 정책 | `src/main/java/.../domain/place/service/PlaceService.java` |
| 장소 상세 API | `src/main/java/.../domain/place/controller/PlaceController.java` |
| DB 접근 | `src/main/java/.../domain/place/dao/PlaceDAO.java` |
| SQL | `src/main/resources/mapper/place/PlaceMapper.xml` |
| 로컬 Redis 설정 | `src/main/resources/application-local.properties` |
| 로컬 Redis 컨테이너 | `compose.yaml` |
| 상세 화면 API 호출 | `src/main/resources/static/js/pages/guide/place-detail.js` |

## 5. 서버 시작 시 동작

`local` 프로필로 애플리케이션을 실행하면 다음 과정이 진행된다.

```text
Spring Boot 시작
→ application-local.properties 로딩
→ localhost:6379 Redis 연결 설정 생성
→ CacheConfig의 @EnableCaching 활성화
→ RedisCacheManager 자동 구성
→ PlaceService를 Spring 캐시 프록시로 등록
→ 서버 요청 대기
```

주요 설정은 다음과 같다.

```properties
spring.cache.type=redis
spring.cache.redis.time-to-live=10m
spring.cache.redis.cache-null-values=false
spring.cache.redis.key-prefix=all-my-trips:
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

`CacheConfig`와 장소 관련 Bean에는 `@Profile("!ui")`가 붙어 있다. 따라서 `ui` 프로필에서는 생성되지 않는다.

## 6. 사용자가 장소 상세를 처음 조회할 때

사용자가 여행 가이드에서 장소 카드를 클릭했다고 가정한다.

```text
/guide
→ 장소 카드 선택
→ /guide/places/100 이동
→ place-detail.js 실행
→ GET /api/places/100 요청
```

서버에서는 다음 순서로 처리된다.

```text
PlaceController.get(100)
→ PlaceService.getDetail(100) 호출
→ Spring Cache가 Redis에서 placeDetail/100 확인
→ 캐시 없음(Cache Miss)
→ getDetail(100) 메서드 본문 실행
→ PostgreSQL 조회
→ PlaceDetailResult 생성
→ Redis에 결과 저장(TTL 10분)
→ JSON 응답 반환
```

`PlaceService`의 핵심 코드는 다음 구조다.

```java
@Cacheable(cacheNames = "placeDetail", key = "#placeId")
public PlaceDetailResult getDetail(Long placeId) {
    PlaceDTO place = get(placeId);
    return new PlaceDetailResult(
            place,
            placeDAO.findImagesByPlaceId(placeId),
            placeDAO.findStylesByPlaceId(placeId)
    );
}
```

첫 조회에서는 다음 SQL들이 실행된다.

1. `places`에서 장소 기본정보 조회
2. `place_images`에서 이미지 목록 조회
3. `place_travel_styles`와 `travel_styles`에서 스타일 목록 조회

반환 객체인 `PlaceDetailResult`, `PlaceDTO`, `PlaceImageResult`, `PlaceStyleResult`는 Redis에 객체 형태로 저장할 수 있도록 `Serializable`을 구현한다.

Redis 키는 다음과 같은 형태로 생성된다.

```text
all-my-trips:placeDetail::100
```

## 7. 같은 장소를 다시 조회할 때

10분이 지나기 전에 같은 API를 다시 요청하면 캐시가 존재한다.

```text
GET /api/places/100
→ PlaceController.get(100)
→ Redis 캐시 확인
→ 캐시 발견(Cache Hit)
→ Redis의 PlaceDetailResult 반환
→ JSON 응답 반환
```

캐시가 적중하면 `PlaceService.getDetail()`의 메서드 본문과 DAO가 실행되지 않으므로 PostgreSQL 조회도 발생하지 않는다.

| 상황 | Redis | PostgreSQL |
|---|---|---|
| 첫 상세 조회 | 조회 후 결과 저장 | 조회 실행 |
| 10분 안에 재조회 | 저장된 결과 반환 | 조회하지 않음 |
| 10분 후 재조회 | 키 만료로 Miss | 다시 조회 |
| 다른 장소 조회 | 다른 키 확인 | 해당 장소 첫 조회라면 실행 |

## 8. 장소를 수정하거나 삭제할 때

DB 데이터가 변경됐는데 Redis에 이전 값이 남으면 사용자가 오래된 정보를 보게 된다. 이를 방지하기 위해 수정과 삭제 메서드에 `@CacheEvict`를 적용했다.

```java
@CacheEvict(cacheNames = "placeDetail", key = "#place.placeId")
public void update(PlaceDTO place) {
    // PostgreSQL 수정
}

@CacheEvict(cacheNames = "placeDetail", key = "#placeId")
public void delete(Long placeId) {
    // PostgreSQL 삭제
}
```

수정 흐름은 다음과 같다.

```text
PUT /api/places/100
→ PostgreSQL 수정
→ update() 정상 완료
→ Redis의 장소 100 캐시 제거
→ 다음 상세 조회에서 최신 DB 값 조회
→ 최신 결과를 Redis에 다시 저장
```

메서드가 예외로 끝나면 기본 설정상 캐시 제거도 실행되지 않는다.

## 9. Redis 장애가 발생했을 때

Redis는 성능 최적화용이므로 Redis 장애 때문에 장소 상세 기능 전체가 중단되어서는 안 된다.

`CacheConfig`의 `CacheErrorHandler`는 Redis 조회·저장·삭제 오류를 경고 로그로 남기고 비즈니스 처리를 계속한다.

```text
Redis 조회 실패
→ WARN 로그 기록
→ PlaceService.getDetail() 실행
→ PostgreSQL 조회
→ 사용자에게 정상 응답
```

이 방식을 Cache Aside 패턴과 장애 시 DB로 우회하는 Fail-open 방식으로 볼 수 있다.

주의할 점은 Redis 장애가 오래 지속되면 모든 요청이 PostgreSQL로 전달되므로 DB 부하가 증가할 수 있다는 것이다. 운영 환경에서는 Redis 연결 상태와 캐시 적중률을 모니터링해야 한다.

## 10. 로컬 실행 및 저장 확인

프로젝트 루트에서 Redis만 실행한다.

```powershell
docker compose up -d redis
docker compose exec redis redis-cli PING
```

정상 응답은 다음과 같다.

```text
PONG
```

애플리케이션은 `local` 프로필로 실행한다. DB 접속정보는 환경변수 또는 로컬 전용 Secret으로 주입한다.

```powershell
$env:SPRING_PROFILES_ACTIVE="local"
.\gradlew.bat bootRun
```

장소 상세 API를 호출한다.

```powershell
Invoke-RestMethod "http://localhost:8080/api/places/{placeId}"
```

Redis에 저장됐는지 확인한다.

```powershell
docker compose exec redis redis-cli --scan --pattern '*placeDetail*'
```

예시 결과:

```text
all-my-trips:placeDetail::100
```

남은 만료시간은 정확한 키를 사용해 확인한다.

```powershell
docker compose exec redis redis-cli TTL 'all-my-trips:placeDetail::100'
```

- 양수: 남은 TTL(초)
- `-1`: 키는 있지만 만료시간이 없음
- `-2`: 키가 존재하지 않음

## 11. 프로필별 현재 상태

| 프로필 | Redis 상태 | 설명 |
|---|---|---|
| `ui` | 비활성 | 기본 프로필. DB·Redis 없이 화면만 검수하기 위한 설정 |
| `local` | 활성 | `localhost:6379` Redis를 사용하는 개발 설정 |
| `prod` | 현재 Redis 자동 구성 제외 | 운영 설정에서 Redis 관련 자동 구성이 제외되어 Redis 캐시로 동작하지 않음 |

현재 기본 프로필은 `ui`이므로 `SPRING_PROFILES_ACTIVE`를 지정하지 않으면 Redis가 적용되지 않는다.

운영 환경에 Redis를 적용하려면 다음 작업이 별도로 필요하다.

1. 운영 Redis 준비(예: 별도 Redis 서버 또는 관리형 서비스)
2. 운영 환경변수로 Redis host, port, 인증정보 주입
3. `application-prod.properties`에서 Redis 자동 구성 제외 항목 검토
4. EC2와 Redis 사이의 네트워크·보안그룹 설정
5. 캐시 적중률, 연결 실패, 응답시간 모니터링

## 12. 현재 확인된 개선사항

- `build.gradle`에 `spring-boot-starter-data-redis` 의존성이 중복 선언되어 있어 한 줄 제거가 필요하다.
- 운영 `prod` 프로필에는 Redis가 아직 활성화되어 있지 않다.
- 캐시 값 직렬화 방식을 별도로 지정하지 않아 현재는 Spring Boot 기본 Redis 캐시 직렬화 설정에 의존한다.
- 운영 전에는 캐시 키 규칙, TTL, 메모리 최대치와 eviction 정책을 확정해야 한다.
- 장소 수정 범위가 이미지·스타일까지 확장되면 관련 변경 시에도 `placeDetail` 캐시를 제거해야 한다.
- Redis 장애 시 DB로 요청이 집중될 수 있으므로 모니터링과 알림이 필요하다.

## 13. 핵심 요약

```text
첫 장소 상세 조회
→ PostgreSQL 조회
→ Redis에 10분 저장

같은 장소 재조회
→ Redis에서 바로 반환
→ PostgreSQL 조회 생략

장소 수정·삭제
→ 해당 Redis 캐시 제거

Redis 장애
→ 경고 로그 기록
→ PostgreSQL 조회로 기능 유지
```

현재 구현의 목적은 반복되는 장소 상세 조회로 인한 PostgreSQL 부하와 응답시간을 줄이는 것이다. Redis는 원본 DB를 대체하지 않으며, 언제든지 다시 생성할 수 있는 임시 조회 결과만 보관한다.

---

작성 기준일: 2026-08-03  
구현 기준 브랜치: `develop`
