# 불충분한 워크플로 검증

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

불충분한 워크플로 검증(결제 단계 건너뛰기).

## 풀이

결제 워크플로의 순서 검증이 없어, 결제 확정 요청을 재생하면 잔액 차감 없이 주문이 완료된다.

1. 로그인 후 살 수 있는 저가 상품을 구매하며 흐름을 본다. `POST /cart/checkout` 후 주문 확인 페이지로 리다이렉트됨을 확인하고 `GET /cart/order-confirmation?order-confirmation=true`를 Repeater로 보낸다.
2. 가죽 재킷을 장바구니에 담는다.
3. Repeater에서 주문 확인 요청을 그대로 재전송한다 → 잔액 차감 없이 주문 완료, 랩 해결.

## 포인트

- "결제 완료" 단계가 선행 단계(실제 결제)를 검증하지 않으면, 확정 요청만 재생해 무료 주문이 가능.
