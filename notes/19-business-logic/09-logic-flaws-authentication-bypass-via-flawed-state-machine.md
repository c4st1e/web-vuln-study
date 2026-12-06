# 결함 있는 상태 머신을 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

결함 있는 상태 머신으로 인증 우회.

## 풀이

로그인 다단계 중 특정 단계를 생략하거나 순서를 바꿔 관리자 역할로 진입.

```
단계2(role 선택) 요청을 생략하고 진행
```

## 포인트

- 상태 전이를 서버가 검증하지 않음.
