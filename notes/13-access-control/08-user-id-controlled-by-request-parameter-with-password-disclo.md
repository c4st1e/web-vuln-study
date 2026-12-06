# 요청 파라미터로 제어되는 사용자 ID: 비밀번호 노출

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

사용자 ID 파라미터로 비밀번호가 노출됨.

## 풀이

`?id=administrator`로 접근하면 비밀번호가 입력 필드 value에 채워져 있다. 소스에서 확인 후 로그인.

## 포인트

- 민감 값을 폼에 프리필하는 결함.
