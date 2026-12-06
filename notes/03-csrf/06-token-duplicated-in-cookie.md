# 토큰이 쿠키에 그대로 복제된 CSRF

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-duplicated-in-cookie)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

토큰이 쿠키에 그대로 복제됨(double-submit). 쿠키를 심어 둘을 일치시킨다.

## 풀이

쿠키 설정 벡터로 `csrf=fake`를 심고, 폼에도 `csrf=fake`를 넣어 둘을 맞춘다.

## 포인트

- 쿠키와 바디가 '같기만' 하면 통과하는 double-submit 결함.
