# 비밀번호 재설정 로직 결함

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비밀번호 재설정 로직 결함으로 타인 계정 탈취.

## 풀이

재설정 요청 본문에 포함된 username을 carlos로 바꾼다.

```
POST /forgot-password  ...  username=carlos&new-password-1=...
```

## 포인트

- 토큰/username을 요청에서 신뢰하는 결함.
