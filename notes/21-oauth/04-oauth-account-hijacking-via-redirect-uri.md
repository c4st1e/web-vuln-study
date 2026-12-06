# redirect_uri를 이용한 OAuth 계정 탈취

- 원문: [Lab](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

redirect_uri로 OAuth 계정 탈취.

## 풀이

`redirect_uri`를 공격자 주소로 바꿔 인가 코드를 탈취, 그 코드로 피해자 계정에 로그인.

```
&redirect_uri=https://attacker.com/
```

## 포인트

- redirect_uri 검증이 느슨.
