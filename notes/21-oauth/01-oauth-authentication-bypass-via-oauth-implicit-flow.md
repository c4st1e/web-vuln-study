# OAuth implicit flow를 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

OAuth implicit flow에서 토큰 검증 부재로 타인 로그인.

## 풀이

로그인 콜백의 POST(email 등)를 victim 값으로 바꿔 전송. 서버가 토큰을 재검증하지 않아 통과.

```
POST /authenticate  {"email":"carlos@...","token":"<내 토큰>"}
```

## 포인트

- implicit flow + 서버 검증 부재.
