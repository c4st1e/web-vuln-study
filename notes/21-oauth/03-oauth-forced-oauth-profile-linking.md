# OAuth 프로필 강제 연결

- 원문: [Lab](https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

강제 OAuth 프로필 연결(계정 탈취).

## 풀이

소셜 프로필 연결 플로우(`/oauth-linking`)에 `state` 파라미터가 없어 CSRF로 피해자 계정에 **내 소셜 프로필을 강제 연결**한다.

1. 블로그에 고전 로그인으로 로그인하고 "Attach a social profile"로 내 소셜 계정을 연결해 본다. 로그아웃 후 "Log in with social media"로 즉시 로그인됨을 확인.
2. 프로필 연결 요청들을 보면 `GET /auth?client_id[...]`의 `redirect_uri`가 `/oauth-linking`으로 인가 코드를 보내고, `state` 파라미터가 없음을 확인(CSRF 취약).
3. 인터셉트를 켜고 다시 "Attach a social profile"을 눌러, 내 소셜 인가 코드가 담긴 `/oauth-linking?code=...` 요청을 가로채 그 URL을 확보한다(코드는 1회용이므로 사용하지 않고 보관).
4. 그 URL을 자동 요청하는 CSRF PoC(예: `<img src=.../oauth-linking?code=STOLEN>`)를 익스플로잇 서버에 올려 피해자에게 전달.
5. 피해자가 열면 피해자 계정에 내 소셜 프로필이 연결된다 → 이후 "Log in with social media"로 내가 피해자 계정에 로그인.

## 포인트

- 연결 플로우에 `state`(CSRF 토큰)가 없으면, 공격자의 인가 코드를 피해자 계정에 강제 연결해 계정 탈취.
