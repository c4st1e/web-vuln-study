# GraphQL로 CSRF 공격하기

- 원문: [Lab](https://portswigger.net/web-security/graphql/lab-graphql-csrf-via-graphql-api)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

GraphQL로 CSRF 공격.

## 풀이

mutation이 `application/x-www-form-urlencoded`나 GET으로 받아지면 CSRF 폼으로 전송.

```
<form method=POST action="/graphql" ...> body=query=mutation{...} </form>
```

## 포인트

- CSRF 토큰·Content-Type 검증 부재.
