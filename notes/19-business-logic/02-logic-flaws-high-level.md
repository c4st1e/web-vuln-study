# 고수준(high-level) 로직 취약점

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

고수준 로직 결함(수량 음수 등)으로 금액 조작.

## 풀이

```
quantity=-1   (총액을 뒤집거나 할인 유발)
```

## 포인트

- 입력 범위 검증 부재.
