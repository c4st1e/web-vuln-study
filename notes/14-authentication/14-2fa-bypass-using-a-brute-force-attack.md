# 무차별 대입으로 2FA 우회하기

- 원문: [Lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

무차별 대입으로 2FA 우회.

## 풀이

Burp 매크로로 로그인 세션을 유지하며 4자리 2FA 코드를 0000~9999 전수 대입.

## 포인트

- 고급 랩. 세션 유지 매크로 + Intruder가 필요.
