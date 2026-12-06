# 노출된 키 없이 알고리즘 혼동을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

노출된 키 없이 알고리즘 혼동.

## 풀이

RS256 공개키가 노출돼 있지 않지만, 두 JWT로부터 공개키 n을 복원(sig2n)해 알고리즘 혼동(RS256→HS256)을 수행한다.

**Part 1 — 토큰 2개 수집:** JWT Editor 설치. 로그인해 `/my-account` JWT를 저장하고, 로그아웃 후 다시 로그인해 두 번째 JWT도 저장한다.

**Part 2 — 공개키 브루트포스:**

```
docker run --rm -it portswigger/sig2n <token1> <token2>
```

출력된 각 X.509 후보로 서버가 서명한 JWT를 만들어, 경로 `/my-account`로 세션 쿠키를 교체해 본다. 200이면 그 X.509가 정답(302+로그인 리다이렉트면 오답, 다음 후보로).

**Part 3 — 악성 대칭키 생성:** 정답 X.509의 Base64 키를 복사. JWT Editor Keys에서 New Symmetric Key → Generate → `k` 값을 복사한 Base64 키로 교체 → 저장.

**Part 4 — 토큰 서명:** 경로를 `/admin`으로. JSON Web Token 탭에서 header `alg`를 `HS256`으로, payload `sub`를 `administrator`로 바꾸고, 방금 만든 대칭키로 Sign한다. 전송 후 `/admin/delete?username=carlos`로 삭제.

## 포인트

- 공개키가 숨겨져 있어도 서명 2개로 n을 수학적으로 복원할 수 있다(sig2n).
- 복원한 공개키를 HMAC 비밀로 써서 RS256→HS256 알고리즘 혼동으로 토큰을 위조.
