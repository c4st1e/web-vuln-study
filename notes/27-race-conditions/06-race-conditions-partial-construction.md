# 부분 생성(partial construction) 경쟁 상태

- 원문: [Lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

부분 생성(partial construction) 경쟁 상태.

## 풀이

객체가 완전히 초기화되기 전의 중간 상태를 동시 요청으로 노린다(예: 비밀번호 설정 전 사용자 생성).

## 포인트

- 고급 랩. 생성 중간 상태 접근이 핵심.
