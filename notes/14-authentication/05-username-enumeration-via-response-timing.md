# 응답 시간으로 사용자명 알아내기

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

응답 시간으로 사용자명 열거, 그 뒤 IP 차단 우회로 비밀번호 대입.

## 풀이

긴 비밀번호를 넣으면 유효 계정에서 해시 계산으로 응답이 느려진다. IP 차단은 `X-Forwarded-For`를 매 요청 변경해 우회.

## 포인트

- 타이밍 사이드채널 + IP 차단 우회 조합.
