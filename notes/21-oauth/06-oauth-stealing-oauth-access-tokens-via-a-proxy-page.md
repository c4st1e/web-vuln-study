# 프록시 페이지로 OAuth 액세스 토큰 탈취하기

- 원문: [Lab](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

프록시 페이지로 OAuth 액세스 토큰 탈취.

## 풀이

피해자 사이트의 반사/프록시 기능으로 토큰이 담긴 fragment를 공격자에게 흘린다.

## 포인트

- 고급 랩. 토큰 전달 경로를 체인으로 구성.
