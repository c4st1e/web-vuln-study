# 오프라인 비밀번호 크래킹

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

오프라인 비밀번호 크래킹.

## 풀이

XSS 등으로 'stay-logged-in' 쿠키를 탈취 → base64 디코드 → md5 해시 크랙 → 로그인.

## 포인트

- 약한 해시(md5)와 예측 가능한 구조가 문제.
