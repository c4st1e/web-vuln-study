# jku 헤더 인젝션을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

jku 헤더 인젝션으로 우회.

## 풀이

exploit 서버에 JWK 세트를 호스팅하고 헤더 `jku`로 가리킨 뒤 그 키로 서명.

```
{"alg":"RS256","jku":"https://EXPLOIT/jwks.json","kid":"..."}
```

## 포인트

- jku 출처를 검증하지 않는 결함.
