# 응답 차이로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

응답 차이로 유효 사용자명을 찾고 비밀번호를 무차별 대입.

## 풀이

Intruder로 username 목록 공격 → "Invalid username" vs 다른 메시지로 유효 계정 식별 → 그 계정에 password 목록 공격.

## 포인트

- 로그인 응답의 미세한 차이가 열거를 허용.
