# 간단한 2FA 우회

- 원문: [Lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

2FA를 단순 우회.

## 풀이

1차 인증 후 2FA 페이지를 건너뛰고 `/my-account`로 직접 이동.

## 포인트

- 서버가 2단계 완료를 강제하지 않는 결함.
