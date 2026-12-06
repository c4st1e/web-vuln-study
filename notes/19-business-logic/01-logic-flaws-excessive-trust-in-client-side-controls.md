# 클라이언트 측 통제를 과도하게 신뢰함

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

클라이언트 측 가격 통제를 과신하는 결함으로 싸게 구매.

## 풀이

요청의 price 값을 직접 수정한다.

```
POST /cart  ...  price=0
```

## 포인트

- 서버가 클라이언트가 보낸 가격을 신뢰.
