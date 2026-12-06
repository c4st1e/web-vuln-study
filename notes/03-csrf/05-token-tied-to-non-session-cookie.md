# 토큰이 세션이 아닌 쿠키에 묶인 CSRF

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

토큰이 세션이 아닌 별도 쿠키에 묶임. 그 쿠키를 주입해 맞춘다.

## 풀이

CSRF 토큰이 세션이 아니라 별도의 `csrfKey` 쿠키에 묶여 있고, 그 `csrfKey`가 세션에 엄격히 고정돼 있지 않은 점을 노린다.

1. 내 계정으로 로그인해 이메일 변경 요청을 Repeater로 보낸다. 세션 쿠키를 바꾸면 로그아웃되지만, `csrfKey` 쿠키만 바꾸면 "토큰 거부"로 끝난다 → `csrfKey`가 세션과 느슨하게 연결돼 있음을 확인.
2. 검색 기능이 검색어를 `Set-Cookie` 헤더에 반영한다. CSRF 방어가 없어 CRLF로 쿠키를 주입할 수 있다.
3. 피해자 브라우저에 내 `csrfKey`를 심는 URL을 만든다:

```
/?search=test%0d%0aSet-Cookie:%20csrfKey=YOUR-KEY%3b%20SameSite=None
```

4. 익스플로잇은 "방어 없는 CSRF" 랩과 동일한 형태의 이메일 변경 폼으로 만들되, 내 CSRF 토큰 값을 넣는다. 자동 제출 `<script>` 대신 쿠키 주입 후 폼을 제출하는 `onerror`를 쓴다:

```html
<img src="https://YOUR-LAB-ID.web-security-academy.net/?search=test%0d%0aSet-Cookie:%20csrfKey=YOUR-KEY%3b%20SameSite=None" onerror="document.forms[0].submit();"/>
```

> 최종 익스플로잇의 이메일 주소는 내 것과 겹치지 않게 바꾼다(중복 이메일은 등록 불가).

## 포인트

- CSRF 토큰·키가 세션에 엄격히 묶이지 않으면 공격자가 자신의 토큰/키 쌍을 피해자에게 주입해 방어를 우회할 수 있다.
- 토큰 주입은 CSRF 방어가 없는 다른 기능(검색→Set-Cookie 반영)의 CRLF 쿠키 주입으로 달성한다.
