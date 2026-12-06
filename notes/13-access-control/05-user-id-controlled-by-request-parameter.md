# 요청 파라미터로 제어되는 사용자 ID

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

요청 파라미터로 사용자 ID가 결정됨(IDOR).

## 풀이

```
/my-account?id=carlos
```

## 포인트

- 남의 ID로 바꿔 접근.
