# API 테스트

- 원문 주제: API testing
- 공식 랩 목록: [LABS.md](../../LABS.md#api-testing)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

API(REST 등)의 결함을 찾는다. 문서화된/숨은 엔드포인트, 과도한 파라미터 처리, 대량 할당(mass assignment), 서버 측 파라미터 오염(SSPP)이 주제.

- 숨은/미사용 엔드포인트: 문서·JS·추측으로 발견
- mass assignment: 클라이언트가 보낸 추가 필드를 서버가 그대로 객체에 바인딩(예: `isAdmin`)
- SSPP: 애플리케이션이 내부 API 호출에 사용자 입력을 이어 붙일 때 `&`, `#` 주입

## 공격 흐름 / 체크리스트

1. API 문서(OpenAPI/Swagger)·클라이언트 JS로 엔드포인트와 파라미터를 수집한다.
2. 문서에 없는 메서드/버전/경로를 추측한다(`/api/v1` → `/api/v2`, DELETE 등).
3. 요청에 추측한 민감 필드를 추가해 mass assignment를 시험한다.
4. 쿼리 문자열/REST 경로에 `&`, `#`, 인코딩을 주입해 내부 파라미터를 오염시킨다(SSPP).

## 자주 쓰는 페이로드

```text
# 숨은 엔드포인트/메서드
GET /api/products/1   →   DELETE /api/products/1
/api/v1/...   /openapi.json   /swagger/index.html

# mass assignment
PATCH /api/user   {"username":"wiener","isAdmin":true}

# SSPP (쿼리 문자열)
...field=value%26internal=admin
...field=value%23            (뒷부분 잘라내기)
```

## 방어 방법

- 바인딩 가능한 필드를 **허용 목록**으로 제한한다(mass assignment 방지).
- 사용하지 않는 엔드포인트·메서드·버전을 제거하거나 인가로 막는다.
- 내부 API 호출에 사용자 입력을 이어 붙일 때 인코딩/검증한다.
- API에도 동일한 인증·인가·레이트리밋을 적용한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [문서를 이용해 API 엔드포인트 공격하기](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation) |[풀이](01-exploiting-api-endpoint-using-documentation.md) |
| ⬜ | 🟡 중급 | [쿼리 문자열의 서버 측 파라미터 오염 공격하기](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string) |[풀이](02-exploiting-server-side-parameter-pollution-in-query-string.md) |
| ⬜ | 🟡 중급 | [사용하지 않는 API 엔드포인트 찾아서 공격하기](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint) |[풀이](03-exploiting-unused-api-endpoint.md) |
| ⬜ | 🟡 중급 | [대량 할당(mass assignment) 취약점 공격하기](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability) |[풀이](04-exploiting-mass-assignment-vulnerability.md) |
| ⬜ | 🔴 고급 | [REST URL의 서버 측 파라미터 오염 공격하기](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url) |[풀이](05-exploiting-server-side-parameter-pollution-in-rest-url.md) |

## 참고

- [PortSwigger — API testing](https://portswigger.net/web-security/api-testing)
- [OWASP — API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
