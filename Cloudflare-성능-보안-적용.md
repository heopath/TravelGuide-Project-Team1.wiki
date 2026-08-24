# Cloudflare 성능·보안 적용

## 1. 왜 HTTPS 외 기능까지 적용했나

초기에는 Cloudflare를 DNS와 HTTPS 프록시로만 사용했습니다. 이 구성만으로도 인증서 관리에는
도움이 되지만, 정적 파일 요청과 악용 요청은 계속 EC2까지 도달합니다.

이번 적용의 목적은 다음 세 가지입니다.

1. 반복해서 내려가는 CSS·JavaScript·이미지는 사용자와 가까운 Cloudflare Edge에서 응답
2. 로그인 무차별 대입과 비용이 드는 AI API의 짧은 시간 반복 호출 차단
3. 회원가입·로그인 요청이 자동화된 봇이 아니라 실제 브라우저에서 시작됐는지 확인

```text
사용자
  → Cloudflare
      ├─ 정적 파일: Edge Cache에서 응답
      ├─ 과도한 API 요청: Rate Limiting에서 차단
      └─ 정상 요청: EC2 Nginx → Spring Boot
                              └─ 로그인·회원가입: Turnstile Siteverify 재검증
```

Cloudflare 한 곳에 보안을 전부 맡기는 구조는 아닙니다. Cloudflare는 원본 서버에 도달하기 전
트래픽을 줄이고, Spring Security·입력 검증·권한 확인은 애플리케이션에서 그대로 수행합니다.

## 2. 현재 적용 상태

| 기능 | 현재 상태 | 실제 효력 |
|---|---|---|
| DNS·HTTPS 프록시 | 적용 완료 | 운영 트래픽이 Cloudflare를 거쳐 HTTPS로 전달됨 |
| 정적 리소스 Cache Rule | Cloudflare 배포 완료 | PR #404 배포 후 원본 Cache-Control과 함께 동작 |
| API Rate Limiting | 적용 완료·활성 | 대상 API에 즉시 적용 중 |
| Turnstile 위젯 | `All My Trips 인증` 관리형 위젯 생성 완료 | PR #404 배포와 운영 키 설정 후 활성화 |
| Cloudflare Tunnel | 미적용 | EC2 설치·DNS 전환·롤백 확인 후 별도 진행 |
| Cloudflare Access | 미적용 | 관리자 허용 이메일과 인증 방식 결정 후 별도 진행 |

관련 코드: [PR #404](https://github.com/heopath/TravelGuide-Project-Team1/pull/404)

## 3. 정적 리소스 Edge Cache

### 적용 대상

`GET`, `HEAD` 요청 중 아래 경로만 캐시 대상으로 지정했습니다.

```text
/css/*
/js/*
/images/*
/media/*
```

HTML과 `/api/*`는 대상에 넣지 않았습니다. 사용자별 HTML이나 로그인·예약 API 응답이
공유 캐시에 저장되면 다른 사용자에게 잘못 전달될 수 있기 때문입니다.

운영 Spring Boot 설정은 다음 수명을 원본 응답에 지정합니다.

| 저장 위치 | TTL | 이유 |
|---|---:|---|
| 브라우저 | 1시간 | 새 배포 후 오래된 파일이 장기간 남는 문제 완화 |
| Cloudflare 같은 공유 캐시 | 1일 | 같은 파일 요청이 EC2까지 반복해서 들어오는 것 감소 |
| 재검증 중 이전 파일 제공 | 1일 | 원본 응답이 잠깐 느려도 화면 리소스를 계속 제공 |

Cloudflare Rule은 원본의 `Cache-Control`을 존중합니다. 따라서 파일별 캐시 수명은 코드로
관리하고, Cloudflare에서 원본 헤더를 무시해 장기간 강제 캐시하지 않습니다.

### 기대 효과

- 사용자에게 가까운 Edge에서 파일을 내려 초기 로딩 시간 단축
- EC2와 Nginx의 반복 정적 파일 요청 감소
- 트래픽이 늘 때 애플리케이션이 동적 API 처리에 자원을 더 사용

## 4. API Rate Limiting

### 현재 규칙

다음 `POST` API를 하나의 규칙으로 보호합니다.

```text
/api/v1/auth/login
/api/v1/auth/signup
/api/v1/ai-guides/generate
/api/v1/ai-trip-plans/generate
/api/v1/support/chat/messages
```

무료 플랜에서 사용할 수 있는 단일 규칙 범위에 맞춰 **IP별 10초 동안 5회 초과 시 10초
차단**으로 설정했습니다.

### 왜 사용하는가

- 로그인 비밀번호를 빠르게 바꿔 대입하는 공격 완화
- 자동 회원가입과 스팸 요청 감소
- 외부 AI 호출처럼 처리 시간이나 비용이 큰 API의 반복 호출 억제
- 악성 요청을 Spring Boot와 DB에 도달하기 전에 차단

Rate Limiting은 정확히 다섯 번째 요청까지만 원본에 도착한다고 보장하는 동시성 제어가
아닙니다. Cloudflare Edge에서 집계·전파되는 동안 초과 요청 일부가 원본에 도달할 수
있으므로, 예약 재고·AI 사용량 같은 핵심 제한은 서버에서도 계속 검사해야 합니다.

## 5. Turnstile은 CAPTCHA인가

넓게 보면 CAPTCHA 계열의 **사람·봇 구분 기능**입니다. 하지만 전통적인 “신호등 사진을
고르세요” 방식과는 다릅니다.

현재 선택한 **관리형(Managed) 모드**에서는 Cloudflare가 브라우저와 요청의 위험도를 보고
검증 방법을 결정합니다. 일반 사용자는 대체로 별도 문제 풀이 없이 통과하고, 의심되는
경우에만 추가 상호작용이 나타납니다.

### 이 프로젝트에 적용할 가치가 있는가

**적용할 가치가 있습니다. 특히 회원가입에는 효과가 분명합니다.**

| 적용 위치 | 판단 | 이유 |
|---|---|---|
| 회원가입 | 권장 | 자동 계정 생성·스팸 계정이 DB에 쌓이기 전에 차단 |
| 로그인 | 권장하되 관찰 필요 | 분산 IP나 느린 자동 대입은 단순 속도 제한만 피할 수 있음 |
| AI 생성 API | 현재는 미적용 | 로그인 사용자 기능이고 Rate Limiting이 있어 위젯까지 붙이면 사용성이 나빠짐 |
| 일반 조회·예약 화면 | 미적용 | 정상 사용자의 반복 행동을 방해할 가능성이 효과보다 큼 |
| 관리자 화면 | Turnstile보다 Access가 적합 | 봇 판별보다 허용된 관리자 신원 확인이 목적이기 때문 |

Rate Limiting과 Turnstile은 역할이 다릅니다.

| 기능 | 묻는 질문 |
|---|---|
| Rate Limiting | “이 IP가 짧은 시간에 너무 많이 요청했는가?” |
| Turnstile | “이 요청이 정상적인 사람의 브라우저 흐름에서 만들어졌는가?” |

예를 들어 봇이 IP를 계속 바꾸면서 천천히 가입하면 IP별 Rate Limiting만으로는 잡기 어렵습니다.
Turnstile은 이 빈틈을 보완합니다. 반대로 실제 사용자가 버튼을 여러 번 눌러 요청이 몰리는
상황은 Rate Limiting이 먼저 줄여줍니다.

### 현재 구현이 화면 위젯으로 끝나지 않는 이유

브라우저 위젯만 붙이면 공격자가 위젯을 거치지 않고 API를 직접 호출할 수 있습니다. 따라서
서버는 로그인·회원가입 전에 Cloudflare `Siteverify` API를 호출합니다.

검증 항목:

- Cloudflare가 반환한 `success` 값
- 로그인 토큰은 `action=login`, 회원가입 토큰은 `action=signup`인지
- 토큰이 운영 호스트 `www.allmytrip.click`에서 발급됐는지
- 토큰이 비어 있거나 2,048자를 넘지 않는지

Turnstile 토큰은 **5분 동안 유효하고 한 번만 사용할 수 있습니다.** 실패한 뒤 같은 토큰을
다시 보내지 않도록 화면에서 위젯을 초기화합니다. Cloudflare 검증 서버에 연결하지 못하면
인증 요청만 `503`으로 거절하는 fail-closed 방식이며, 여행 조회 같은 다른 기능은 영향을
받지 않습니다.

## 6. 운영 활성화와 롤백

비밀 키는 Wiki·Git·이슈·PR·로그에 기록하지 않습니다. EC2의 다음 파일에만 넣습니다.

```bash
sudoedit /opt/all-my-trips/shared/app.env
```

```dotenv
CLOUDFLARE_TURNSTILE_ENABLED=true
CLOUDFLARE_TURNSTILE_SITE_KEY=<사이트 키>
CLOUDFLARE_TURNSTILE_SECRET_KEY=<비밀 키>
CLOUDFLARE_TURNSTILE_EXPECTED_HOSTNAME=www.allmytrip.click
```

배포·설정 후 확인:

1. 로그인 화면에서 관리형 위젯이 정상 완료되는지 확인
2. 올바른 계정으로 로그인 성공
3. 잘못된 비밀번호 후 위젯이 새 토큰으로 초기화되는지 확인
4. 회원가입 성공 후 로그인 화면으로 이동하는지 확인
5. Turnstile Analytics에서 Siteverify 성공·실패 비율 확인
6. 서버 로그에 사이트 키·비밀 키·토큰이 남지 않는지 확인

문제가 생기면 다음 값만 바꾸고 서비스를 재시작합니다. 위젯과 Siteverify 검증이 함께
꺼져 기존 로그인·회원가입 흐름으로 돌아갑니다.

```dotenv
CLOUDFLARE_TURNSTILE_ENABLED=false
```

## 7. 포트폴리오·발표에서 설명할 문장

> Cloudflare를 HTTPS 프록시로만 사용하지 않고, 정적 파일은 Edge Cache로 원본 부하를
> 줄였습니다. 로그인·AI API는 Rate Limiting으로 반복 호출을 막고, 회원가입과 로그인은
> Turnstile 토큰을 서버에서 다시 검증해 자동화 요청을 차단했습니다. HTML과 사용자별 API는
> 캐시하지 않아 성능과 데이터 안전 범위를 분리했습니다.

대시보드를 촬영할 때는 계정 ID·원본 IP·사이트 키·비밀 키를 가립니다. Tunnel과 Access는
실제 운영 전환이 끝나기 전에는 적용 완료라고 설명하지 않습니다.

## 8. 공식 참고 자료

- [Cloudflare Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/)
- [Cloudflare Rate Limiting Rules](https://developers.cloudflare.com/waf/rate-limiting-rules/)
- [Cloudflare Turnstile 서버 측 검증](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)
- [Cloudflare Turnstile 위젯 모드](https://developers.cloudflare.com/turnstile/concepts/widget/)

## 관련 문서

- [[도메인·Cloudflare·Nginx·HTTPS 설정|도메인-Cloudflare-Nginx-HTTPS]]
- [[기능 구현 영상 시나리오|기능-구현-영상-시나리오]]
- [[EC2 운영 환경변수 및 API 키 관리|EC2-운영-환경변수-및-API-키-관리]]
