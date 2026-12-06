# 연결 상태 공격으로 Host 검증 우회하기

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

연결 상태 공격으로 Host 검증 우회.

## 풀이

같은 연결의 첫 요청은 정상 Host로 검증을 통과시키고, 이후 요청에 악성 Host를 넣는다(연결 재사용).

## 포인트

- 고급 랩. 첫 요청만 검증하는 상태 기반 결함.
