# 약한 서명 키를 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-weak-signing-key)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

약한 서명 키로 JWT 위조.

## 풀이

HS256 서명키가 약해(공개 워드리스트에 존재) hashcat으로 크랙한 뒤, 그 키로 administrator 토큰을 재서명한다.

**Part 1 — 비밀키 브루트포스:** JWT Editor 설치. 로그인 후 `/my-account` JWT를 Repeater로, `/admin`은 관리자만 접근 가능 확인. JWT를 hashcat으로 크랙:

```
hashcat -a 0 -m 16500 <YOUR-JWT> /path/to/jwt.secrets.list
```

약한 비밀 `secret1`이 드러난다.

**Part 2 — 서명키 생성:** Decoder로 그 비밀을 Base64 인코딩. JWT Editor Keys → New Symmetric Key → Generate → `k` 값을 Base64(secret)로 교체 → 저장.

**Part 3 — 토큰 서명:** `GET /admin`의 JSON Web Token 탭에서 payload `sub`를 `administrator`로. 하단 Sign → 위 키 선택, "Don't modify header" 유지 → 전송. `/admin/delete?username=carlos`로 삭제.

## 포인트

- HS256 비밀이 사전에 있는 약한 값이면 오프라인 크랙(hashcat -m 16500) 후 임의 토큰을 위조할 수 있다.
