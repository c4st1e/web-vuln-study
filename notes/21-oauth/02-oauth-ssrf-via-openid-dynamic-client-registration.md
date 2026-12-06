# OpenID 동적 클라이언트 등록을 이용한 SSRF

- 원문: [Lab](https://portswigger.net/web-security/oauth/openid/lab-oauth-ssrf-via-openid-dynamic-client-registration)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

OpenID 동적 클라이언트 등록으로 SSRF.

## 풀이

등록 시 `logo_uri`/`jwks_uri` 등을 내부/Collaborator로 지정해 서버가 그 URL을 가져오게 한다.

```
"logo_uri":"http://169.254.169.254/..."
```

## 포인트

- 동적 등록이 받은 URL을 서버가 패치.
