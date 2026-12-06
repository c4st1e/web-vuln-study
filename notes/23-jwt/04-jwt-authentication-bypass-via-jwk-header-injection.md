# jwk 헤더 인젝션을 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jwk-header-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

jwk 헤더 인젝션으로 우회.

## 풀이

서버가 JWT 헤더의 `jwk`(내장 공개키)를 그대로 신뢰해 서명을 검증한다. 내 키로 서명하고 그 공개키를 헤더에 심는다.

1. JWT Editor 설치. 로그인 후 `/my-account` JWT를 Repeater로, 경로 `/admin`은 관리자만 접근 가능 확인.
2. JWT Editor Keys → New RSA Key → Generate로 키쌍 생성.
3. `GET /admin` 요청의 JSON Web Token 탭에서 payload `sub`를 `administrator`로 변경.
4. 하단 Attack → **Embedded JWK** → 방금 만든 RSA 키 선택. 헤더에 `jwk` 파라미터(내 공개키)가 추가됨.
5. 전송 → 관리자 패널 접근. `/admin/delete?username=carlos`로 삭제.

## 포인트

- 서버가 토큰에 담긴 `jwk`로 검증하면, 공격자가 자기 키로 서명하고 그 공개키를 동봉해 임의 토큰을 위조할 수 있다.
