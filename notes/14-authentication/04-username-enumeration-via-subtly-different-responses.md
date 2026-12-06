# 미묘한 응답 차이로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

미묘하게 다른 응답으로 사용자명 열거.

## 풀이

Intruder로 응답 길이/문구의 아주 작은 차이(마침표 유무 등)를 관찰해 유효 계정을 찾는다.

## 포인트

- Grep-Match/Length 컬럼으로 차이를 정렬.
