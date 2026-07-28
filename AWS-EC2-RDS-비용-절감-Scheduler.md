# AWS EC2·RDS 비용 절감 Scheduler

## 1. Scheduler를 만든 이유

개발 서버를 24시간 실행할 필요는 없지만 EC2와 RDS를 계속 켜 두면 사용하지 않는 밤과 주말에도 컴퓨팅 비용이 발생합니다.

당시 AWS 비용 화면에서 이번 달 예상 비용이 약 `US$22.83`으로 표시되어 평일 수업·개발 시간만 서버를 운영하도록 자동 일정을 만들었습니다.

이 값은 당시 화면을 기준으로 한 예시이며 실제 청구액은 리전, 인스턴스, 스토리지, 공인 IPv4, 크레딧에 따라 달라집니다.

## 2. 사용 시간 계산

한 달을 730시간, 평일을 22일로 가정했습니다.

### EC2

```text
평일 09:00~18:00
9시간 × 22일 = 198시간

(730 - 198) ÷ 730 × 100
≈ 72.9% 컴퓨팅 시간 감소
```

### RDS

```text
평일 08:30~18:10
9시간 40분 × 22일 ≈ 213시간

(730 - 213) ÷ 730 × 100
≈ 70.9% 컴퓨팅 시간 감소
```

총 청구액이 같은 비율로 줄어드는 것은 아닙니다. EBS, RDS 스토리지·백업, 공인 IPv4 같은 비용은 중지 중에도 남을 수 있습니다.

## 3. 최종 일정

시간대는 모두 `Asia/Seoul`입니다.

| 일정 이름 | 실행 시간 | 대상 |
|---|---|---|
| `amt-rds-start` | 평일 08:30 | RDS 시작 |
| `amt-ec2-start` | 평일 09:00 | EC2 시작 |
| `amt-ec2-stop` | 평일 18:00 | EC2 중지 |
| `amt-rds-stop` | 평일 18:10 | RDS 중지 |

Cron:

```text
cron(30 8 ? * MON-FRI *)
cron(0 9 ? * MON-FRI *)
cron(0 18 ? * MON-FRI *)
cron(10 18 ? * MON-FRI *)
```

> 캡처에서 요일이 `MON-FF`처럼 보이는 경우가 있었지만 정확한 값은 `MON-FRI`입니다.

## 4. 시작·중지 순서

시작:

```text
08:30 RDS 시작
09:00 EC2 시작
```

EC2가 시작될 때 DB가 준비되어 있도록 RDS를 먼저 시작합니다.

중지:

```text
18:00 EC2 중지
18:10 RDS 중지
```

Spring Boot 연결이 남아 있을 수 있으므로 EC2를 먼저 중지합니다.

## 5. 최소 권한 IAM 정책

EventBridge Scheduler 실행 역할에는 지정한 EC2와 RDS를 시작·중지할 권한만 부여합니다.

필요 작업:

```text
ec2:StartInstances
ec2:StopInstances
rds:StartDBInstance
rds:StopDBInstance
```

리소스 ARN에는 실제 계정 번호와 리소스를 사용하되 Wiki에는 공개하지 않습니다.

역할 신뢰 대상:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Service": "scheduler.amazonaws.com"
  },
  "Action": "sts:AssumeRole"
}
```

## 6. RDS 일정 입력

RDS 시작 대상:

```text
Amazon RDS → StartDBInstance
```

RDS 중지 대상:

```text
Amazon RDS → StopDBInstance
```

입력 JSON:

```json
{
  "DbInstanceIdentifier": "all-my-trip-postgresql"
}
```

필드명은 대소문자를 구분합니다.

```text
올바름: DbInstanceIdentifier
잘못됨: DBInstanceIdentifier
```

## 7. EC2 일정 입력

EC2 시작 대상:

```text
Amazon EC2 → StartInstances
```

EC2 중지 대상:

```text
Amazon EC2 → StopInstances
```

입력 JSON:

```json
{
  "InstanceIds": [
    "<EC2_INSTANCE_ID>"
  ]
}
```

## 8. 재시도와 암호화

개발 환경 기준 예시:

- 최대 이벤트 기간: 1시간
- 재시도: 최대 3회
- DLQ: 선택 사항

Scheduler의 암호화는 기본 AWS 소유 키로 충분합니다. 별도 고객 관리형 KMS 키는 특별한 보안 요구가 있을 때만 생성합니다.

## 9. Scheduler 비용

일정 4개가 평일에 한 번씩 실행되면:

```text
4회 × 22일 = 월 약 88회 호출
```

이는 EventBridge Scheduler의 현재 월별 무료 호출량 범위보다 매우 작습니다. 다만 AWS 요금 정책은 변경될 수 있으므로 공식 요금 페이지를 확인합니다.

## 10. 야간·주말에 작업할 때

필요하면 EC2와 RDS를 수동으로 시작할 수 있습니다.

```text
RDS 시작
  → Available 확인
EC2 시작
  → 상태 검사 통과 확인
작업
  → EC2 중지
  → RDS 중지
```

평일 중지 일정 이후에 수동으로 켰다면 작업이 끝난 뒤 직접 중지해야 합니다.

주말에는 평일 일정이 실행되지 않으므로 수동으로 켠 서버가 자동으로 꺼지지 않습니다.

## 11. 중지해도 남는 비용

| 항목 | 중지 시 상태 |
|---|---|
| EC2 컴퓨팅 | 중지 |
| RDS 컴퓨팅 | 중지 |
| EC2 EBS | 계속 과금 가능 |
| RDS 스토리지·백업 | 계속 과금 가능 |
| 공인 IPv4·탄력적 IP | 구성에 따라 계속 과금 가능 |
| Scheduler | 월 약 88회 호출 |

EC2가 중지된 시간에 `main`으로 push하면 SSM 배포가 실패할 수 있습니다. 운영 시간에 병합하거나 서버를 먼저 시작합니다.

## 12. RDS 자동 재시작 주의

RDS는 장기간 중지 상태를 계속 유지할 수 없으며 AWS가 일정 기간 후 자동으로 다시 시작할 수 있습니다. 장기 미사용 시 Scheduler 상태와 RDS 실행 상태를 주기적으로 확인합니다.

## 13. 완료 기준

- [ ] 최소 권한 정책 생성
- [ ] Scheduler 실행 역할 생성
- [ ] 신뢰 대상 `scheduler.amazonaws.com`
- [ ] 시간대 `Asia/Seoul`
- [ ] RDS 시작·중지 일정 생성
- [ ] EC2 시작·중지 일정 생성
- [ ] `DbInstanceIdentifier` 대소문자 확인
- [ ] 일정 4개가 활성 상태
- [ ] 첫 자동 시작과 중지 확인
- [ ] Billing과 Budget 알림 확인

