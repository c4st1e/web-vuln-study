# 토큰이 사용자 세션에 묶이지 않은 CSRF

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

토큰이 세션에 묶이지 않음. 공격자 계정의 유효 토큰을 재사용.

## 풀이

공격자 세션에서 유효한 csrf 토큰을 얻어 폼에 하드코딩한다.

```
<input type="hidden" name="csrf" value="공격자_계정의_유효_토큰">
```

## 포인트

- 토큰이 사용자 세션과 연결됐는지 검증하지 않는 결함.
