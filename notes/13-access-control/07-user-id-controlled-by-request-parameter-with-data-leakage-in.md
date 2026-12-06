# 요청 파라미터로 제어되는 사용자 ID: 리다이렉트로 데이터 유출

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

리다이렉트 응답 본문에 데이터가 유출됨.

## 풀이

`?id=carlos`로 요청하면 302로 넘어가기 전 본문에 계정 데이터가 포함된다. Repeater로 본문 확인.

## 포인트

- 브라우저는 리다이렉트를 따라가 숨기지만 본문엔 데이터가 있다.
