# web-vuln-study

PortSwigger Web Security Academy를 공부하며 정리하는 웹 취약점 스터디 노트입니다.

> **비공식 개인 학습 노트입니다.** PortSwigger와 관련이 없으며, 강의와 랩의 저작권은 [PortSwigger](https://portswigger.net/web-security)에 있습니다. 이 저장소에는 강의 본문을 옮기지 않고, 랩 제목 번역·공식 링크·직접 쓴 노트만 둡니다.

## 구성

| 경로 | 내용 |
|---|---|
| [LABS.md](LABS.md) | 전체 랩 278개의 한글 제목, 난이도, 공식 링크 |
| [notes/](notes/) | 주제별 개념 정리와 랩 풀이 노트 |
| [notes/_TEMPLATE.md](notes/_TEMPLATE.md) | 랩 풀이 노트 템플릿 |

## 주제별 진행 상황

| # | 주제 | 🟢 초급 | 🟡 중급 | 🔴 고급 | 합계 | 푼 랩 |
|---:|---|---:|---:|---:|---:|---:|
| 1 | [SQL 인젝션](notes/01-sql-injection/README.md) | 2 | 16 | – | 18 | 0 |
| 2 | [크로스 사이트 스크립팅 (XSS)](notes/02-xss/README.md) | 9 | 16 | 5 | 30 | 0 |
| 3 | [크로스 사이트 요청 위조 (CSRF)](notes/03-csrf/README.md) | 1 | 10 | – | 11 | 0 |
| 4 | [클릭재킹](notes/04-clickjacking/README.md) | 3 | 2 | – | 5 | 0 |
| 5 | [DOM 기반 취약점](notes/05-dom-based/README.md) | – | 5 | 2 | 7 | 0 |
| 6 | [교차 출처 리소스 공유 (CORS)](notes/06-cors/README.md) | 2 | 1 | – | 3 | 0 |
| 7 | [XML 외부 엔티티 (XXE) 인젝션](notes/07-xxe/README.md) | 2 | 6 | 1 | 9 | 0 |
| 8 | [서버 측 요청 위조 (SSRF)](notes/08-ssrf/README.md) | 2 | 3 | 2 | 7 | 0 |
| 9 | [HTTP 요청 스머글링](notes/09-request-smuggling/README.md) | – | 15 | 7 | 22 | 0 |
| 10 | [OS 명령어 인젝션](notes/10-os-command-injection/README.md) | 1 | 4 | – | 5 | 0 |
| 11 | [서버 측 템플릿 인젝션 (SSTI)](notes/11-ssti/README.md) | – | 5 | 2 | 7 | 0 |
| 12 | [경로 순회](notes/12-path-traversal/README.md) | 1 | 5 | – | 6 | 0 |
| 13 | [접근 통제 취약점](notes/13-access-control/README.md) | 9 | 4 | – | 13 | 0 |
| 14 | [인증 취약점](notes/14-authentication/README.md) | 3 | 9 | 2 | 14 | 0 |
| 15 | [WebSocket](notes/15-websockets/README.md) | 1 | 1 | – | 2 | 0 |
| 16 | [웹 캐시 포이즈닝](notes/16-web-cache-poisoning/README.md) | – | 9 | 4 | 13 | 0 |
| 17 | [안전하지 않은 역직렬화](notes/17-deserialization/README.md) | 1 | 6 | 3 | 10 | 0 |
| 18 | [정보 노출](notes/18-information-disclosure/README.md) | 4 | 1 | – | 5 | 0 |
| 19 | [비즈니스 로직 취약점](notes/19-business-logic/README.md) | 4 | 7 | 1 | 12 | 0 |
| 20 | [HTTP Host 헤더 공격](notes/20-host-header/README.md) | 2 | 4 | 1 | 7 | 0 |
| 21 | [OAuth 인증](notes/21-oauth/README.md) | 1 | 4 | 1 | 6 | 0 |
| 22 | [파일 업로드 취약점](notes/22-file-upload/README.md) | 2 | 4 | 1 | 7 | 0 |
| 23 | [JWT 공격](notes/23-jwt/README.md) | 2 | 4 | 2 | 8 | 0 |
| 24 | [필수 스킬](notes/24-essential-skills/README.md) | – | 2 | – | 2 | 0 |
| 25 | [프로토타입 오염](notes/25-prototype-pollution/README.md) | – | 9 | 1 | 10 | 0 |
| 26 | [GraphQL API 취약점](notes/26-graphql/README.md) | 1 | 4 | – | 5 | 0 |
| 27 | [경쟁 상태 (Race condition)](notes/27-race-conditions/README.md) | 1 | 4 | 1 | 6 | 0 |
| 28 | [NoSQL 인젝션](notes/28-nosql-injection/README.md) | 2 | 2 | – | 4 | 0 |
| 29 | [API 테스트](notes/29-api-testing/README.md) | 1 | 3 | 1 | 5 | 0 |
| 30 | [웹 LLM 공격](notes/30-llm-attacks/README.md) | 3 | 4 | 1 | 8 | 0 |
| 31 | [웹 캐시 디셉션](notes/31-web-cache-deception/README.md) | 1 | 3 | 1 | 5 | 0 |
| 32 | [MCP 서버 취약점](notes/32-mcp-server/README.md) | 3 | 2 | 1 | 6 | 0 |
| | **합계** | **64** | **174** | **40** | **278** | **0** |

## 작성 규칙

- 강의 본문을 번역하거나 그대로 옮기지 않고, 이해한 내용을 직접 씁니다.
- PortSwigger 사이트의 이미지와 다이어그램은 가져오지 않습니다. 필요하면 직접 그립니다.
- 모든 노트에 해당 강의·랩의 공식 링크를 답니다.
- 상업적으로 이용하지 않습니다.

## 출처

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [All labs](https://portswigger.net/web-security/all-labs)
