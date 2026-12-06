# 약한 서명 키를 이용한 JWT 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-weak-signing-key)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

약한 서명 키로 JWT 위조.

## 풀이

HS256 토큰의 키를 무차별 대입 후, 그 키로 administrator 토큰을 서명.

```
hashcat -m 16500 jwt.txt wordlist   →  jwt_tool로 재서명
```

## 포인트

- 약한 비밀키가 문제.
