# GitHub 자동화 및 코드 검토 도구

> 최종 정리: 2026-08-20
> 대상 저장소: `heopath/TravelGuide-Project-Team1`

## 1. 문서 목적

PR 검토, 보안 검사, 빌드·테스트, 릴리스 문서와 웹 디자인 검증에 사용하는 GitHub 도구를 정리합니다.

도구를 많이 설치하는 것보다 **역할이 겹치지 않도록 필요한 도구만 운영하는 것**을 원칙으로 합니다. 아래 도구들은 실제 서비스 실행 파일에 포함되지 않으므로 애플리케이션 자체가 무거워지지는 않습니다. 다만 GitHub Actions 실행 시간과 AI 크레딧은 사용할 수 있습니다.

## 2. 한눈에 보기

| 필요한 작업 | 담당 도구 | 현재 상태 |
|---|---|---|
| AI PR 리뷰 | Kilo Code Reviews | 사용 중 |
| 보안 취약점 검사 | CodeQL | 사용 중 |
| 릴리스 초안 작성 | Release Drafter | 사용 중 |
| Java·JavaScript 빌드 및 테스트 | Gradle/npm CI | 추가 예정, 최우선 |
| 라이브러리 업데이트 | Dependabot | 추가 예정 |
| 화면 변경 비교 | Percy | 디자인 작업 시 검토 |
| Wiki·문서 형식 및 링크 검사 | Markdownlint + Lychee | 필요 시 검토 |
| 중복·복잡도·코드 품질 검사 | SonarQube Cloud | CodeQL과 일부 중복, 선택 사항 |
| 기존 AI 리뷰 | CodeRabbit | Kilo로 대체, 신규 사용 중단 |

## 3. 현재 사용 중인 도구

### 3.1 Kilo Code Reviews

PR 변경 내용을 AI가 읽고 버그, 보안, 테스트 누락 등을 검토해 GitHub에 댓글을 남깁니다.

현재 설정:

- GitHub 연결: `Connected`
- 자동 리뷰: `Enable AI Code Review` 켜짐
- 기본 모델: `Auto Free`
- 리뷰 방식: `Balanced`
- PR Gate Threshold: `Off`

`PR Gate Threshold: Off`는 리뷰 실패로 PR 병합을 막지 않는다는 뜻입니다. **리뷰 기능 자체는 켜져 있습니다.**

#### 자동 리뷰

저장소 설정이 저장되어 있으면 다음 상황에서 자동으로 실행됩니다.

- 새 PR 생성
- 기존 PR에 새 커밋 푸시
- PR 다시 열기

설정 전에 이미 열려 있던 PR에는 자동 리뷰가 소급 적용되지 않을 수 있습니다. 이때는 새 커밋을 푸시하거나 수동으로 호출합니다.

#### 수동 리뷰

PR 댓글에 다음과 같이 작성합니다.

```text
@kilocode-bot 이 PR 전체를 리뷰해줘
```

수동 호출은 **댓글을 작성한 사람마다 Kilo 계정 연결이 필요합니다.** 팀원이 호출했을 때 `Link your Kilo account`가 나타나면 팀원이 직접 링크를 열고 자신의 GitHub 계정과 Kilo 계정을 연결해야 합니다.

수동 호출 조건:

1. 호출한 사람의 Kilo 계정이 있어야 합니다.
2. 자신의 GitHub 계정을 Kilo에 연결해야 합니다.
3. 무료 모델을 선택하거나 사용 가능한 크레딧이 있어야 합니다.
4. 저장소에 KiloConnect와 Kilo Code Bot 접근 권한이 있어야 합니다.

자동 리뷰만 사용하는 경우에는 팀원이 매번 댓글로 봇을 호출할 필요가 없습니다.

#### 동작하지 않을 때 확인

1. Kilo `Code Reviews` 화면에서 GitHub가 `Connected`인지 확인합니다.
2. `Enable AI Code Review`가 켜져 있는지 확인합니다.
3. 모델이 `Auto Free` 또는 사용 가능한 유료 모델인지 확인합니다.
4. 화면 아래의 `Save Configuration`을 눌렀는지 확인합니다.
5. Kilo의 `Jobs` 탭에서 실행 기록을 확인합니다.
6. 수동 호출자에게 계정 연결 안내가 왔다면 호출자 본인이 연결합니다.

공식 문서: [Kilo Code Reviews](https://kilo.ai/docs/automate/code-reviews/overview), [Kilo for GitHub](https://kilo.ai/docs/code-with-ai/platforms/github)

### 3.2 CodeQL

Java, JavaScript·TypeScript와 GitHub Actions 설정의 보안 문제를 검사합니다.

- 대상 브랜치: `main`, `develop`
- PR 또는 브랜치 변경 시 GitHub Actions에서 검사
- 결과 확인: PR의 `Checks` 또는 저장소의 `Security → Code scanning`
- 역할: SQL Injection, XSS, 위험한 API 사용, 코드에 포함된 보안 문제 탐지

CodeQL은 코드 리뷰 댓글을 작성하는 AI가 아닙니다. 보안 검사 결과를 Check로 보여줍니다.

공식 문서: [About code scanning with CodeQL](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)

### 3.3 Release Drafter

PR 제목과 라벨을 바탕으로 다음 릴리스의 초안을 자동으로 만듭니다.

- `develop → main` 병합 후 릴리스 초안 확인
- 위치: 저장소 `Releases`의 Draft 항목
- 자동 생성된 내용은 최종 배포 전에 사람이 버전, 제목, 주요 변경 사항을 확인합니다.
- 기존 릴리스를 그대로 복사하는 기능이 아니라 설정된 카테고리와 PR 정보를 이용해 새 초안을 작성합니다.

관련 파일:

- `.github/release-drafter.yml`
- `.github/workflows/release-drafter.yml`

공식 문서: [Release Drafter](https://github.com/release-drafter/release-drafter)

### 3.4 CodeRabbit 운영 방침

기존 PR에는 CodeRabbit 댓글이 남아 있을 수 있지만, 신규 AI 리뷰는 Kilo를 기준으로 운영합니다.

두 AI 리뷰 도구를 동시에 사용하면 같은 내용을 중복 지적하고 알림이 많아질 수 있습니다. Kilo가 안정적으로 동작하는 것을 확인한 뒤 CodeRabbit GitHub App이 남아 있다면 저장소 접근을 제거합니다.

## 4. 다음에 추가할 도구

### 4.1 Gradle/npm CI — 최우선

AI 리뷰와 보안 검사가 있어도 실제 프로젝트가 빌드되고 테스트가 통과하는지는 별도 확인이 필요합니다.

추가할 워크플로 예시:

- 파일: `.github/workflows/ci.yml`
- 실행 시점: `main`, `develop` 대상 PR과 두 브랜치의 push
- Java: `./gradlew test`
- JavaScript: `src/test/js`에서 `npm ci`, `npm test`
- 실패 시 PR의 Check를 빨간색으로 표시

도구별 차이:

| 도구 | 확인하는 내용 |
|---|---|
| Kilo | 코드 변경을 읽고 문제 가능성을 리뷰 |
| CodeQL | 보안 취약점 검사 |
| Gradle/npm CI | 실제 빌드와 자동 테스트 실행 |

Gradle CI는 별도 프로그램을 설치하는 방식이 아니라 GitHub Actions 워크플로 파일을 추가하는 방식입니다. `setup-gradle`을 사용하면 의존성 캐시로 실행 시간을 줄일 수 있습니다.

공식 문서: [Gradle setup action](https://github.com/gradle/actions/tree/main/setup-gradle)

### 4.2 Dependabot

오래된 Gradle·npm 라이브러리와 GitHub Actions 버전을 확인해 업데이트 PR을 자동으로 만듭니다.

권장 대상:

- Gradle
- npm (`src/test/js`)
- GitHub Actions

권장 주기: 매주 1회

Dependabot PR도 Gradle/npm CI를 통과해야 안전하게 병합할 수 있으므로 CI를 먼저 추가합니다. Kilo는 봇이 만든 PR을 기본적으로 자동 리뷰하지 않을 수 있습니다.

관련 파일: `.github/dependabot.yml`

공식 문서: [Dependabot 설정](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)

### 4.3 Percy — 디자인 작업 시

PR 전후의 웹페이지 화면을 캡처해 시각적으로 비교합니다.

도움이 되는 상황:

- 예약 페이지 레이아웃 수정
- 반응형 화면 수정
- CSS 변경으로 다른 페이지가 깨지는 문제 확인
- 버튼, 카드, 푸터 위치가 의도치 않게 달라지는 문제 탐지

초기 화면 기준 이미지와 테스트 시나리오 관리가 필요하므로 디자인 수정 범위가 커질 때 도입합니다.

공식 문서: [Percy documentation](https://www.browserstack.com/docs/percy)

### 4.4 Markdownlint + Lychee — 문서 작업 시

- Markdownlint: Markdown 제목, 목록, 공백 등 문서 형식을 검사합니다.
- Lychee: Wiki와 문서에 포함된 깨진 링크를 검사합니다.

Wiki와 릴리스 문서가 늘어나 문서 오류가 자주 발생할 때 추가합니다. Wiki는 별도 Git 저장소이므로 프로젝트 저장소 문서와 Wiki 문서를 각각 검사할지 먼저 정해야 합니다.

공식 문서: [markdownlint-cli](https://github.com/igorshubovych/markdownlint-cli), [Lychee Action](https://github.com/lycheeverse/lychee-action)

### 4.5 SonarQube Cloud — 선택 사항

중복 코드, 복잡도, 유지보수성, 코드 냄새와 테스트 커버리지를 분석합니다.

CodeQL과 역할이 일부 겹치고 설정 및 알림이 늘어나므로 현재는 필수가 아닙니다. 코드 품질 지표나 커버리지 관리가 필요해질 때 추가합니다.

## 5. 권장 적용 순서

1. **Gradle/npm CI**로 PR마다 빌드와 테스트 실행
2. **Dependabot**으로 의존성 업데이트 자동화
3. 예약 페이지 등 디자인 수정이 본격화되면 **Percy** 추가
4. 문서가 더 늘어나면 **Markdownlint + Lychee** 추가
5. 코드 품질 지표가 필요할 때만 **SonarQube Cloud** 검토

## 6. 운영 원칙

- 역할이 겹치는 AI 리뷰 도구는 동시에 여러 개 사용하지 않습니다.
- 도구가 만든 결과는 참고 자료이며, 최종 병합 판단은 담당자가 합니다.
- 처음부터 모든 Check를 병합 필수 조건으로 설정하지 않습니다.
- 도구가 안정적으로 동작하고 오탐 기준을 정한 뒤 필수 Check로 전환합니다.
- AI 리뷰 비용을 줄이기 위해 기본 모델은 `Auto Free`로 운영합니다.
- 자동화 설정을 바꾼 뒤에는 실제 PR 한 건으로 동작 여부를 확인합니다.
