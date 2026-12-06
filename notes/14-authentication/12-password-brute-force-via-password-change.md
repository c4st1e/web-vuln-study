# 비밀번호 변경 기능으로 비밀번호 무차별 대입하기

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비밀번호 변경 기능으로 무차별 대입.

## 풀이

현재 비밀번호가 틀렸을 때 응답/동작 차이를 이용해, 변경 폼으로 carlos의 비밀번호를 대입한다.

## 포인트

- 변경 기능의 오류 처리 차이를 사이드채널로 사용.
