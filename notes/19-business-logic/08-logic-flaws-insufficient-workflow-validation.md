# 불충분한 워크플로 검증

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

불충분한 워크플로 검증(결제 단계 건너뛰기).

## 풀이

장바구니 확정/결제 순서를 건너뛰고 주문 완료 엔드포인트를 직접 호출.

## 포인트

- 서버가 단계 완료 상태를 강제하지 않음.
