# jwk 헤더 인젝션을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jwk-header-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

jwk 헤더 인젝션으로 우회.

## 풀이

공격자 키쌍을 만들어 헤더 `jwk`에 공개키를 심고 그 키로 서명.

```
jwt_tool token -X i   (jwk 주입)
```

## 포인트

- 서버가 토큰 내장 jwk를 신뢰하는 결함.
