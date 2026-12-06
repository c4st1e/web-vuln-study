# 미묘한 응답 차이로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

미묘하게 다른 응답으로 사용자명 열거.

## 풀이

1. 틀린 자격증명으로 로그인 시도 후 `POST /login`을 Intruder로 보내고 `username`을 페이로드 위치로 둔다.
2. 후보 사용자명 목록을 Simple list로 넣는다.
3. Settings > Grep - Extract에서 에러 메시지 `Invalid username or password.`를 추출 규칙으로 추가하고 공격 시작.
4. 결과를 추출 컬럼으로 정렬하면 **한 응답만 미묘하게 다르다** — 마침표 대신 끝에 공백이 붙은 오타. 그 사용자명을 기록.
5. 해당 사용자명을 고정하고 `password`에 페이로드 위치를 둔 뒤 비밀번호 목록으로 브루트포스:

```
username=identified-user&password=§invalid-password§
```

6. 302(또는 길이 다른) 응답의 비밀번호로 로그인.

## 포인트

- 유효 사용자명일 때 에러 문구가 미세하게 달라지는(공백 하나) 차이로 사용자 열거.
- Grep-Extract 정렬로 "다른 하나"를 찾는 것이 핵심.
