# 클라이언트 측 리다이렉트로 SameSite Strict 우회하기

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

SameSite Strict를 사이트 내 클라이언트 리다이렉트로 우회.

## 풀이

세션 쿠키가 `SameSite=Strict`다. 사이트 내부의 **클라이언트 측 리다이렉트 가젯**을 경유하면 최종 요청이 same-site로 간주돼 쿠키가 붙는다.

1. 댓글 작성 시 `/post/comment/confirmation?postId=x`로 갔다가 몇 초 뒤 글로 돌아오는데, 이 리다이렉트가 `commentConfirmationRedirect.js`로 **클라이언트 측** 처리되고 `postId`로 경로를 동적 구성함을 확인.
2. `postId`에 임의 문자열을 넣으면 `/post/<그문자열>`로 리다이렉트됨을 확인. 경로 트래버설을 주입:

```
/post/comment/confirmation?postId=1/../../my-account/change-email?email=attacker@evil.net
```

브라우저가 URL을 정규화해 `/my-account/change-email`로 이동 → same-site 요청이라 Strict 쿠키가 붙는다.
3. 익스플로잇 서버에서 이 URL로 top-level 네비게이션시키는 스크립트를 전달한다.

## 포인트

- 온사이트 클라이언트 리다이렉트를 디딤돌로 삼으면 최종 네비게이션이 same-site가 되어 Strict 쿠키 제약을 우회.
