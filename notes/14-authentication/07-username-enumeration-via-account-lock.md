# 계정 잠금으로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

계정 잠금 동작으로 사용자명 열거.

## 풀이

여러 번 틀렸을 때 잠금 메시지가 뜨는 계정이 유효 계정. 식별 후 제한 내 비밀번호 대입.

## 포인트

- 잠금 응답 자체가 존재를 누설.
