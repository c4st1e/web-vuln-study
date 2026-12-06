# 크로스 사이트 요청 위조 (CSRF)

- 원문 주제: Cross-site request forgery (CSRF)
- 공식 랩 목록: [LABS.md](../../LABS.md#csrf)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.

## 핵심 개념

- 

## 공격 흐름 / 체크리스트

1. 

## 자주 쓰는 페이로드

```text

```

## 방어 방법

- 

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [방어가 전혀 없는 CSRF 취약점](https://portswigger.net/web-security/csrf/lab-no-defenses) | |
| ⬜ | 🟡 중급 | [토큰 검증이 요청 메서드에 따라 달라지는 CSRF](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method) | |
| ⬜ | 🟡 중급 | [토큰 검증이 토큰 존재 여부에 따라 달라지는 CSRF](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present) | |
| ⬜ | 🟡 중급 | [토큰이 사용자 세션에 묶이지 않은 CSRF](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session) | |
| ⬜ | 🟡 중급 | [토큰이 세션이 아닌 쿠키에 묶인 CSRF](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie) | |
| ⬜ | 🟡 중급 | [토큰이 쿠키에 그대로 복제된 CSRF](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-duplicated-in-cookie) | |
| ⬜ | 🟡 중급 | [메서드 오버라이드로 SameSite Lax 우회하기](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-lax-bypass-via-method-override) | |
| ⬜ | 🟡 중급 | [클라이언트 측 리다이렉트로 SameSite Strict 우회하기](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect) | |
| ⬜ | 🟡 중급 | [형제(sibling) 도메인으로 SameSite Strict 우회하기](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-sibling-domain) | |
| ⬜ | 🟡 중급 | [Referer 검증이 헤더 존재 여부에 따라 달라지는 CSRF](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present) | |
| ⬜ | 🟡 중급 | [Referer 검증이 허술한 CSRF](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-broken) | |

## 참고

- 
