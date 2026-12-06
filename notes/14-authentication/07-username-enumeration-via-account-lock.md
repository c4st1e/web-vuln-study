# 계정 잠금으로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

계정 잠금 동작으로 사용자명 열거.

## 풀이

유효 사용자명은 여러 번 실패하면 계정 잠금 메시지가 떠서 응답이 달라진다.

1. `POST /login`을 Intruder로, cluster bomb. `username`에 페이로드 위치, body 끝에 빈 페이로드 위치 추가:

```
username=§invalid-username§&password=example§§
```

2. 첫 위치: 사용자명 목록. 둘째 위치: Null payloads 5개(각 사용자명을 5회 반복). 공격 시작.
3. 결과에서 한 사용자명만 응답이 길고 `You have made too many incorrect login attempts.` 메시지가 뜬다 → 유효 사용자명.
4. 그 사용자명으로 sniper 공격, `password`에 비밀번호 목록 + 에러 메시지 grep 추출로 브루트포스해 로그인.

## 포인트

- 계정 잠금 동작 자체가 "유효 사용자명" 신호가 되어 열거에 악용된다.
