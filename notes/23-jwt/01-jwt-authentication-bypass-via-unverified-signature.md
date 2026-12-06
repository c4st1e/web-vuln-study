# 서명을 검증하지 않는 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서명을 검증하지 않는 JWT로 인증 우회.

## 풀이

서버가 JWT 서명을 검증하지 않아, 페이로드만 바꿔도 통과한다.

1. 로그인 후 `GET /my-account`의 세션 쿠키가 JWT임을 확인한다. Inspector로 페이로드를 보면 `sub`에 내 사용자명이 있다. 그 요청을 Repeater로 보낸다.
2. 경로를 `/admin`으로 바꿔 보내면 관리자만 접근 가능(현재 거부).
3. Inspector에서 `sub`를 `wiener` → `administrator`로 바꾸고 Apply changes(서명은 그대로 둔다).
4. 다시 보내면 관리자 패널 접근 성공.
5. 응답의 `/admin/delete?username=carlos`로 요청해 carlos 삭제.

## 포인트

- 서명 미검증이면 서명을 손대지 않고 `sub`만 바꿔 임의 사용자로 위장 가능.
