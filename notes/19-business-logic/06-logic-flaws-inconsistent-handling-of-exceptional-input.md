# 예외적인 입력을 일관성 없이 처리함

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

예외적 입력을 일관성 없이 처리.

## 풀이

이메일 등 필드에 아주 긴 값을 넣어 잘림이 발생하게 하고, 그로 인해 권한 도메인으로 해석되게 한다.

## 포인트

- 길이 제한/잘림의 불일치를 악용.
