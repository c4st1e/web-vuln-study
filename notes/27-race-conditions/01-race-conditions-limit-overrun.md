# 한도 초과(limit overrun) 경쟁 상태

- 원문: [Lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

한도 초과 경쟁 상태(쿠폰/할인 중복 적용).

## 풀이

할인 코드 적용에 "이미 적용됨" 제한이 있지만, 동시 요청으로 그 제한 검사 전에 여러 번 적용(limit overrun)한다.

1. 로그인해 최저가 상품에 할인 코드를 적용하며 흐름을 본다. `POST /cart`(담기), `POST /cart/coupon`(쿠폰 적용). 쿠폰 재적용 시 "Coupon already applied" 확인.
2. 상태가 세션에 서버 측 저장되고 세션 키로 묶임을 확인(collision 가능성).
3. `POST /cart/coupon` 쿠폰 적용 요청을 그룹으로 복제해 20개 이상 만든다.
4. single-packet attack(또는 last-byte sync)으로 **병렬** 전송한다.
5. 검사-갱신 사이의 창에서 쿠폰이 여러 번 적용돼 총액이 크게 깎인다 → 결제.

## 포인트

- "1회 제한"의 검사와 상태 갱신 사이 레이스 창에서 동시 요청으로 한도를 초과 적용.
- single-packet attack으로 요청들을 거의 동시에 서버에 도달시킨다.
