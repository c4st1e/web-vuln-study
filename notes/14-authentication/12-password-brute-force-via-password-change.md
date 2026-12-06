# 비밀번호 변경 기능으로 비밀번호 무차별 대입하기

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비밀번호 변경 기능으로 무차별 대입.

## 풀이

비밀번호 변경 폼이 username을 hidden으로 받고, 현재 비밀번호 오류 시 새 비밀번호 두 값이 다르면 `New passwords do not match`, 같으면 계정 잠금으로 **응답이 갈린다**. 이 차이로 현재 비밀번호를 열거한다.

1. 현재 비밀번호를 맞게, 새 비밀번호 두 개를 다르게 넣은 `POST /my-account/change-password`를 Intruder로 보낸다.
2. `username=carlos`로 바꾸고 `current-password`에 페이로드 위치, 새 비밀번호 둘은 서로 다른 값 고정:

```
username=carlos&current-password=§incorrect-password§&new-password-1=123&new-password-2=abc
```

3. 비밀번호 목록을 넣고, `New passwords do not match`를 grep match로 플래그.
4. 그 메시지가 뜬 응답의 비밀번호가 carlos의 현재 비밀번호 → 그 값으로 로그인.

## 포인트

- 틀린 비번: 보통 에러. 맞는 비번 + 새 비번 불일치: "불일치" 메시지. 이 응답 차이가 오라클이 된다.
