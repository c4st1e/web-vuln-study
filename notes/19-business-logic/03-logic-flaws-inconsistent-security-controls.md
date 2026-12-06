# 일관성 없는 보안 통제

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

일관성 없는 보안 통제를 악용(이메일 도메인으로 권한 상승).

## 풀이

회사 도메인 이메일로 가입/변경하면 관리자 기능이 열린다. 이메일 변경 기능으로 `@dontwannacry.com` 등으로 바꾼다.

## 포인트

- 가입 이후 이메일 변경에 같은 통제가 없는 불일치.
