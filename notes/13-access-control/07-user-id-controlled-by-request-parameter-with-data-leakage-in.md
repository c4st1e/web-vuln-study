# 요청 파라미터로 제어되는 사용자 ID: 리다이렉트로 데이터 유출

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

리다이렉트 응답 본문에 데이터가 유출됨.

## 풀이

1. 제공된 자격증명으로 로그인해 계정 페이지를 연다.
2. 그 요청을 Repeater로 보내 `id` 파라미터를 `carlos`로 바꾼다.
3. 응답은 홈으로 리다이렉트(302)되지만, **본문에는 carlos의 API 키가 그대로 담겨 있다**.
4. 그 API 키를 제출한다.

## 포인트

- 리다이렉트 응답이라도 본문이 함께 전송되면 데이터가 샌다. 브라우저는 본문을 버리지만 Repeater로는 읽을 수 있다.
