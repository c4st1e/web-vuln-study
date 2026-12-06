# OAuth 프로필 강제 연결

- 원문: [Lab](https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

강제 OAuth 프로필 연결(계정 탈취).

## 풀이

state 부재를 악용해, 공격자 소셜 계정의 연결 콜백을 피해자가 실행하게 만든다. 이후 공격자 소셜로 피해자 계정 로그인.

## 포인트

- CSRF 방어(state) 부재.
