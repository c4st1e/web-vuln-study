# 숨겨진 GraphQL 엔드포인트 찾기

- 원문: [Lab](https://portswigger.net/web-security/graphql/lab-graphql-find-the-endpoint)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

숨겨진 GraphQL 엔드포인트를 찾는다.

## 풀이

`/graphql`, `/api`, `/graphql/v1` 등을 탐색하고 introspection이 막혔으면 제안(suggestions)으로 추론.

```
POST /api  {"query":"{__typename}"}
```

## 포인트

- 엔드포인트 발견 + introspection 우회.
