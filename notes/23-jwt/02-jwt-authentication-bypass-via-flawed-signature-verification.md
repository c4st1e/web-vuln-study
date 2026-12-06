# 결함 있는 서명 검증을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

결함 있는 서명 검증(alg:none 허용) 우회.

## 풀이

헤더 `alg`를 `none`으로 바꾸고 서명 부분을 비운다.

```
{"alg":"none"} . {"sub":"administrator"} .
```

## 포인트

- none 알고리즘을 허용하는 결함.
