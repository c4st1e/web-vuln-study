# 허술한 무차별 대입 방어: IP 차단

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

IP 기반 무차별 대입 차단을 우회.

## 풀이

N회 실패 전 자신의 유효 계정으로 로그인해 카운터를 리셋하는 패턴을 섞는다(Intruder Pitchfork).

## 포인트

- 차단 조건(연속 실패)을 중간 성공으로 깨뜨린다.
