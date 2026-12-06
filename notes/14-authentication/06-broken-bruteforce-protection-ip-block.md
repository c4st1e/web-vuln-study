# 허술한 무차별 대입 방어: IP 차단

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

IP 기반 무차별 대입 차단을 우회.

## 풀이

3회 연속 실패 시 IP가 임시 차단되지만, 한도 도달 전에 **내 계정으로 성공 로그인하면 실패 카운터가 리셋**되는 허점을 이용한다.

1. `POST /login`을 Intruder로 보내 pitchfork 공격, `username`/`password` 두 곳에 페이로드 위치.
2. Resource pool에서 Maximum concurrent requests를 1로 설정(순서 보장).
3. position 1(username): 내 사용자명과 `carlos`를 번갈아 배치. 내 것이 먼저, `carlos`를 100회 이상 반복.
4. position 2(password): 내 비밀번호를 각 후보 앞에 끼워 넣어, 내 사용자명 줄에는 내 비밀번호가 정렬되게 한다.
5. 공격 실행 → 내 성공 로그인이 주기적으로 카운터를 리셋하는 사이사이에 carlos 비밀번호를 시도한다.
6. carlos 로그인 성공 응답(길이/상태 다름)에서 비밀번호를 찾아 로그인.

## 포인트

- IP 차단이 "성공 로그인 시 카운터 리셋"으로 무력화. 내 로그인과 피해자 시도를 교차시켜 차단을 회피.
