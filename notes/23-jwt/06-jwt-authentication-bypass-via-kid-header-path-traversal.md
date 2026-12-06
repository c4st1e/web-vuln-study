# kid 헤더 경로 순회를 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

kid 헤더 경로 순회로 우회.

## 풀이

`kid`를 예측 가능한 파일(예: `/dev/null`)로 지정하고 그에 맞는 키(빈 키)로 서명.

```
{"alg":"HS256","kid":"../../../../dev/null"}  → 빈 바이트로 HMAC
```

## 포인트

- kid를 파일 경로로 그대로 사용하는 결함.
