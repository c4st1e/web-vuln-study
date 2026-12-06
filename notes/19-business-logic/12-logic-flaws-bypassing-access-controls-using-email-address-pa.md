# 이메일 주소 파싱 차이로 접근 통제 우회하기

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-bypassing-access-controls-using-email-address-parsing-discrepancies)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

이메일 주소 파싱 차이로 접근 통제 우회.

## 풀이

인코딩/서브어드레싱 등으로, 등록 검증과 권한 판정이 이메일을 다르게 해석하게 만든다.

## 포인트

- 고급 랩. 파서 간 불일치(검증 vs 권한)가 핵심.
