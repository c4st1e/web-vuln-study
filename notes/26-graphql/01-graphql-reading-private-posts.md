# 비공개 GraphQL 게시물에 접근하기

- 원문: [Lab](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비공개 GraphQL 게시물에 접근.

## 풀이

게시물 쿼리에 비공개 글의 id를 직접 지정.

```
query { blogPost(id:3){ title content } }
```

## 포인트

- id만 알면 인가 없이 조회되는 결함.
