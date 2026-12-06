# 한도 초과(limit overrun) 경쟁 상태

- 원문: [Lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

한도 초과 경쟁 상태(쿠폰/할인 중복 적용).

## 풀이

같은 할인 적용 요청을 동시에 다수 전송(single-packet).

## 포인트

- 검사와 반영 사이의 창을 병렬 요청으로 파고든다.
