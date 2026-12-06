# 노출된 키 없이 알고리즘 혼동을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

노출된 키 없이 알고리즘 혼동.

## 풀이

두 개의 JWT로부터 서버의 RSA 공개키를 유도(복원)한 뒤, 그것으로 HS256 위조.

## 포인트

- 고급 랩. 공개키 복원 도구(rsa_sign2n 등)가 필요.
