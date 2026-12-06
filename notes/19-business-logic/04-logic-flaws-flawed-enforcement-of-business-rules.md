# 비즈니스 규칙을 허술하게 적용함

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비즈니스 규칙을 허술하게 적용(쿠폰 중복 등).

## 풀이

할인 코드를 번갈아 적용해 규칙(1회 제한)을 우회.

```
NEWCUST5 → SIGNUP30 → NEWCUST5 ...
```

## 포인트

- 중복/순서에 대한 검증 부재.
