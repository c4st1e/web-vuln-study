# 서명을 검증하지 않는 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서명을 검증하지 않는 JWT로 인증 우회.

## 풀이

페이로드의 `sub`/`username`을 administrator로 바꾸고 서명을 그대로(또는 비워) 전송.

## 포인트

- 서버가 서명을 검증하지 않는 결함.
