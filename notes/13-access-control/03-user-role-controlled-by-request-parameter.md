# 요청 파라미터로 제어되는 사용자 권한(role)

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

요청 파라미터로 역할이 결정됨.

## 풀이

요청/쿠키의 `Admin=true`(또는 roleid)를 설정해 관리자 기능 접근.

```
Cookie: Admin=true
```

## 포인트

- 역할을 클라이언트 값으로 신뢰하는 결함.
