# 미들웨어를 통한 비밀번호 재설정 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

미들웨어를 통한 비밀번호 재설정 포이즈닝.

## 풀이

```
POST /forgot-password
X-Forwarded-Host: COLLABORATOR
```

재설정 링크가 Collaborator로 생성되어 토큰이 유출된다.

## 포인트

- 링크 생성에 신뢰 못 할 헤더를 사용.
