# 암호화 오라클을 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

암호화 오라클을 이용한 인증 우회.

## 풀이

암호화/복호화가 노출된 기능(예: 쿠키 암호화)을 오라클로 삼아, 원하는 평문의 암호문을 만들어 인증을 위조.

## 포인트

- 고급 랩. 패딩/블록 동작을 관찰해 토큰을 위조.
