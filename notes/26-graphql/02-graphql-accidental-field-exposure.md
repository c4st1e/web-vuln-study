# 비공개 GraphQL 필드가 실수로 노출됨

- 원문: [Lab](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비공개 GraphQL 필드가 실수로 노출됨.

## 풀이

introspection 또는 제안 기능으로 숨은 필드를 찾아 쿼리.

```
query { users { id username password } }
```

## 포인트

- 스키마에 민감 필드가 그대로 노출.
