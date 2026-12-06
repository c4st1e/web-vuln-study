# GraphQL API 취약점

- 원문 주제: GraphQL API vulnerabilities
- 공식 랩 목록: [LABS.md](../../LABS.md#graphql)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

GraphQL은 단일 엔드포인트에서 유연한 쿼리를 받는다. 결함 영역:

- 인가 누락: 쿼리로 비공개 필드·레코드 접근
- introspection 노출: 전체 스키마가 드러나 공격 표면 파악
- 숨은 엔드포인트·필드: 비활성처럼 보여도 접근 가능
- 배치 쿼리(aliasing)로 레이트리밋·브루트포스 방어 우회
- GraphQL over POST/GET로 CSRF

## 공격 흐름 / 체크리스트

1. GraphQL 엔드포인트를 찾는다(`/graphql`, `/api`, `/graphql/v1` 등). Burp/InQL가 도움.
2. introspection 쿼리로 스키마를 덤프한다(막혀 있으면 제안(suggestions) 기능으로 추론).
3. 비공개 필드·레코드를 직접 쿼리해 인가 누락을 본다.
4. alias로 한 요청에 여러 시도를 담아 브루트포스/레이트리밋을 우회한다.
5. mutation이 GET이나 CSRF 가능한 방식으로 받는지 본다.

## 자주 쓰는 페이로드

```text
# introspection
{"query":"{ __schema { types { name fields { name } } } }"}

# 비공개 게시물 직접 접근
{ blogPost(id:3) { title content isPrivate } }

# alias 배치 (브루트포스)
{ a: login(pw:"0000"){token} b: login(pw:"0001"){token} ... }

# CSRF (mutation을 GET/폼으로)
GET /graphql?query=mutation{...}
```

## 방어 방법

- 모든 필드·레코드에 **서버 측 인가 검사**를 건다(GraphQL이 인가를 대신하지 않음).
- 운영에서 introspection과 제안 기능을 끈다.
- 쿼리 깊이·복잡도·레이트리밋을 두고, alias 남용을 제한한다.
- mutation은 CSRF 토큰과 적절한 메서드/Content-Type을 요구한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [비공개 GraphQL 게시물에 접근하기](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts) |[풀이](01-graphql-reading-private-posts.md) |
| ⬜ | 🟡 중급 | [비공개 GraphQL 필드가 실수로 노출됨](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure) |[풀이](02-graphql-accidental-field-exposure.md) |
| ⬜ | 🟡 중급 | [숨겨진 GraphQL 엔드포인트 찾기](https://portswigger.net/web-security/graphql/lab-graphql-find-the-endpoint) |[풀이](03-graphql-find-the-endpoint.md) |
| ⬜ | 🟡 중급 | [GraphQL 무차별 대입 방어 우회하기](https://portswigger.net/web-security/graphql/lab-graphql-brute-force-protection-bypass) |[풀이](04-graphql-brute-force-protection-bypass.md) |
| ⬜ | 🟡 중급 | [GraphQL로 CSRF 공격하기](https://portswigger.net/web-security/graphql/lab-graphql-csrf-via-graphql-api) |[풀이](05-graphql-csrf-via-graphql-api.md) |

## 참고

- [PortSwigger — GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql)
