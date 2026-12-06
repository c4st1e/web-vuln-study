# 정보 노출을 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

정보 노출을 이용해 인증 우회.

## 풀이

`/admin`이 거부되며 노출하는 정보(예: 특정 헤더가 필요)를 읽고, 그 조건을 맞춰 접근.

```
GET /admin  → "only accessible from X" 등 힌트
```

## 포인트

- 거부 메시지 자체가 우회 조건을 알려 준다.
