# notes

주제별 개념 정리와 랩 풀이 노트를 모아 두는 폴더입니다.

> **비공식 개인 학습 노트입니다.** PortSwigger와 관련이 없으며, 강의와 랩의 저작권은 [PortSwigger](https://portswigger.net/web-security)에 있습니다. 강의 본문은 옮기지 않고, 직접 이해한 내용만 씁니다.

## 폴더 구조

```text
notes/
├── README.md              ← 이 파일 (주제 목차, 작성 현황)
├── _TEMPLATE.md           ← 랩 풀이 노트 템플릿
├── 01-sql-injection/
│   ├── README.md          ← 주제 개념 정리 + 랩 목록
│   ├── 01-retrieve-hidden-data.md   ← 랩 풀이 노트
│   └── ...
├── 02-xss/
└── ...                    (주제 32개)
```

## 작성 현황

- 개념 정리: **32 / 32** 주제
- 랩 풀이: **278 / 278** 개
- "개념"은 주제 README의 빈 칸이 모두 채워졌는지, "풀이"는 폴더 안 풀이 노트 수입니다.

| # | 주제 | 🟢 초급 | 🟡 중급 | 🔴 고급 | 개념 | 풀이 |
|---:|---|---:|---:|---:|:---:|---:|
| 1 | [SQL 인젝션](01-sql-injection/README.md) | 2 | 16 | – | ✅ | 18 / 18 |
| 2 | [크로스 사이트 스크립팅 (XSS)](02-xss/README.md) | 9 | 16 | 5 | ✅ | 30 / 30 |
| 3 | [크로스 사이트 요청 위조 (CSRF)](03-csrf/README.md) | 1 | 10 | – | ✅ | 11 / 11 |
| 4 | [클릭재킹](04-clickjacking/README.md) | 3 | 2 | – | ✅ | 5 / 5 |
| 5 | [DOM 기반 취약점](05-dom-based/README.md) | – | 5 | 2 | ✅ | 7 / 7 |
| 6 | [교차 출처 리소스 공유 (CORS)](06-cors/README.md) | 2 | 1 | – | ✅ | 3 / 3 |
| 7 | [XML 외부 엔티티 (XXE) 인젝션](07-xxe/README.md) | 2 | 6 | 1 | ✅ | 9 / 9 |
| 8 | [서버 측 요청 위조 (SSRF)](08-ssrf/README.md) | 2 | 3 | 2 | ✅ | 7 / 7 |
| 9 | [HTTP 요청 스머글링](09-request-smuggling/README.md) | – | 15 | 7 | ✅ | 22 / 22 |
| 10 | [OS 명령어 인젝션](10-os-command-injection/README.md) | 1 | 4 | – | ✅ | 5 / 5 |
| 11 | [서버 측 템플릿 인젝션 (SSTI)](11-ssti/README.md) | – | 5 | 2 | ✅ | 7 / 7 |
| 12 | [경로 순회](12-path-traversal/README.md) | 1 | 5 | – | ✅ | 6 / 6 |
| 13 | [접근 통제 취약점](13-access-control/README.md) | 9 | 4 | – | ✅ | 13 / 13 |
| 14 | [인증 취약점](14-authentication/README.md) | 3 | 9 | 2 | ✅ | 14 / 14 |
| 15 | [WebSocket](15-websockets/README.md) | 1 | 1 | – | ✅ | 2 / 2 |
| 16 | [웹 캐시 포이즈닝](16-web-cache-poisoning/README.md) | – | 9 | 4 | ✅ | 13 / 13 |
| 17 | [안전하지 않은 역직렬화](17-deserialization/README.md) | 1 | 6 | 3 | ✅ | 10 / 10 |
| 18 | [정보 노출](18-information-disclosure/README.md) | 4 | 1 | – | ✅ | 5 / 5 |
| 19 | [비즈니스 로직 취약점](19-business-logic/README.md) | 4 | 7 | 1 | ✅ | 12 / 12 |
| 20 | [HTTP Host 헤더 공격](20-host-header/README.md) | 2 | 4 | 1 | ✅ | 7 / 7 |
| 21 | [OAuth 인증](21-oauth/README.md) | 1 | 4 | 1 | ✅ | 6 / 6 |
| 22 | [파일 업로드 취약점](22-file-upload/README.md) | 2 | 4 | 1 | ✅ | 7 / 7 |
| 23 | [JWT 공격](23-jwt/README.md) | 2 | 4 | 2 | ✅ | 8 / 8 |
| 24 | [필수 스킬](24-essential-skills/README.md) | – | 2 | – | ✅ | 2 / 2 |
| 25 | [프로토타입 오염](25-prototype-pollution/README.md) | – | 9 | 1 | ✅ | 10 / 10 |
| 26 | [GraphQL API 취약점](26-graphql/README.md) | 1 | 4 | – | ✅ | 5 / 5 |
| 27 | [경쟁 상태 (Race condition)](27-race-conditions/README.md) | 1 | 4 | 1 | ✅ | 6 / 6 |
| 28 | [NoSQL 인젝션](28-nosql-injection/README.md) | 2 | 2 | – | ✅ | 4 / 4 |
| 29 | [API 테스트](29-api-testing/README.md) | 1 | 3 | 1 | ✅ | 5 / 5 |
| 30 | [웹 LLM 공격](30-llm-attacks/README.md) | 3 | 4 | 1 | ✅ | 8 / 8 |
| 31 | [웹 캐시 디셉션](31-web-cache-deception/README.md) | 1 | 3 | 1 | ✅ | 5 / 5 |
| 32 | [MCP 서버 취약점](32-mcp-server/README.md) | 3 | 2 | 1 | ✅ | 6 / 6 |

## 작성 예시

[01-sql-injection](01-sql-injection/README.md)이 다 채워진 예시입니다. 새 주제를 쓸 때 형식을 참고하세요.

- **개념 정리** ([README](01-sql-injection/README.md)): 핵심 개념 → 공격 흐름/체크리스트 → 자주 쓰는 페이로드 → 방어 방법 → 랩 목록 → 참고
- **랩 풀이** (예: [로그인 우회](01-sql-injection/02-login-bypass.md)): 목표 → 정찰 → 풀이 → 포인트

## 노트 쓰는 방법

### 개념 정리

1. 주제 폴더의 `README.md`를 엽니다. 섹션 제목은 이미 들어 있습니다.
2. `- ` 처럼 비어 있는 칸을 내 말로 채웁니다.
3. 참고한 자료는 맨 아래 "참고"에 링크합니다.

### 랩 풀이

1. [_TEMPLATE.md](_TEMPLATE.md)를 주제 폴더에 복사합니다.
2. 파일 이름은 `번호-짧은-영문-이름.md` 형식으로 짓습니다. 예: `01-retrieve-hidden-data.md`
3. 주제 README의 랩 표에서 해당 행의 "노트" 칸에 `[풀이](파일이름.md)` 링크를 겁니다.
4. 랩을 풀면 상태를 ⬜에서 ✅로 바꿉니다. 바꿀 곳은 세 군데입니다.
   - 주제 README의 랩 표
   - [LABS.md](../LABS.md)
   - 루트 [README.md](../README.md)의 "푼 랩" 숫자

## 작성 규칙

- 강의 본문을 번역하거나 그대로 옮기지 않고, 이해한 내용을 직접 씁니다.
- PortSwigger 사이트의 이미지와 다이어그램은 가져오지 않습니다. 필요하면 직접 그립니다.
- 모든 노트에 해당 강의와 랩의 공식 링크를 답니다.
- 상업적으로 이용하지 않습니다.
