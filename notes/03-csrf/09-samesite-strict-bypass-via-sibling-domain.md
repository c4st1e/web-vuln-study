# 형제(sibling) 도메인으로 SameSite Strict 우회하기

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-sibling-domain)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

SameSite Strict를 형제(sibling) 도메인에서 우회.

## 풀이

같은 사이트로 분류되는 형제 도메인의 XSS/WebSocket을 발판으로 요청을 발생시킨다.

## 포인트

- Strict는 site 단위라 형제 도메인은 same-site다. 형제 도메인의 취약점이 필요.
