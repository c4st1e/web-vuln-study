# 알고리즘 혼동을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

알고리즘 혼동(RS256↔HS256)으로 우회.

## 풀이

서버 공개키를 얻어 HMAC 비밀로 사용, HS256으로 토큰을 서명.

```
jwt_tool token -X k -pk public.pem
```

## 포인트

- 고급 랩. 공개키를 HMAC 키로 오용하게 만드는 결함.
