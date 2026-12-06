# 경쟁 상태로 요청 횟수 제한 우회하기

- 원문: [Lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-bypassing-rate-limits)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

경쟁 상태로 요청 횟수 제한을 우회.

## 풀이

로그인 rate limit이 username별 서버 측 카운터로 enforced된다. 카운터 증가 전 창에 다수 비밀번호를 동시 전송해 제한을 우회한다.

1. 내 계정에 틀린 비밀번호를 3회 초과 넣으면 임시 차단됨을 확인. 다른 사용자명은 정상 메시지 → 차단이 username별임을 확인.
2. 실패 횟수가 서버 측에 저장되므로, "시도 제출"과 "카운터 증가" 사이 레이스 창이 있다고 추론.
3. Turbo Intruder로 `POST /login`을 carlos 고정, 비밀번호 목록(아래)을 single-packet attack으로 한 번에 전송:

```
123123, abc123, football, monkey, letmein, shadow, master, 666666,
qwertyuiop, 123321, mustang, 123456, password, 12345678, qwerty,
123456789, 12345, 1234, 111111, 1234567, dragon, 1234567890, michael,
654321, superman, 1qaz2wsx, baseball, 7777777, 121212, 000000
```

4. 동시 도달로 카운터가 오르기 전에 여러 시도가 처리된다. 성공(302) 응답의 비밀번호로 로그인.

> 15분 제한이 있고 리셋 시 carlos 비밀번호가 바뀌니 유의.

## 포인트

- rate limit 카운터의 증가가 요청 처리보다 늦으면, 동시 요청이 같은 "0회" 상태를 공유해 제한을 넘는다.
