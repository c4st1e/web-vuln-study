# 알고리즘 혼동을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

알고리즘 혼동(RS256↔HS256)으로 우회.

## 풀이

RS256 공개키가 `/jwks.json`에 노출돼 있다. 이 공개키를 HMAC 비밀로 사용하는 알고리즘 혼동(RS256→HS256).

**Part 1 — 공개키 획득:** JWT Editor 설치. `/jwks.json`에서 JWK Set의 공개키 JWK 객체를 복사(주변 배열 문자 제외).

**Part 2 — 악성 서명키 생성:**
1. JWT Editor Keys → New RSA Key → JWK 옵션으로 복사한 JWK 붙여넣기 → 저장.
2. 그 키 우클릭 → **Copy Public Key as PEM**.
3. Decoder로 이 PEM을 Base64 인코딩해 복사.
4. New Symmetric Key → Generate → `k` 값을 방금의 Base64(PEM)로 교체 → 저장.

**Part 3 — 토큰 서명:** `GET /admin`의 JSON Web Token 탭에서 header `alg`를 `HS256`, payload `sub`를 `administrator`로. 하단 Sign → 위 대칭키 선택, "Don't modify header" 유지 → OK. 전송 후 `/admin/delete?username=carlos`.

## 포인트

- 공개키(PEM)를 HMAC 대칭 비밀로 써서 RS256→HS256 혼동. 서버가 같은 공개키로 HMAC 검증하면 통과.
- 08(no exposed key)과 달리 공개키가 `/jwks.json`에 바로 노출돼 sig2n이 불필요.
