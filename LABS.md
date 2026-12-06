# PortSwigger Web Security Academy 랩 목록 (한글)

> **비공식 개인 학습 노트입니다.** PortSwigger와 관련이 없으며, 강의와 랩의 저작권은 [PortSwigger](https://portswigger.net/web-security)에 있습니다. 이 저장소에는 강의 본문을 옮기지 않고, 랩 제목 번역·공식 링크·직접 쓴 노트만 둡니다.

공식 [All labs](https://portswigger.net/web-security/all-labs) 페이지 기준, 2026-12-06 확인. 총 **278개** 랩, 32개 주제.

- 한글 제목은 이해를 돕기 위한 비공식 번역이고, 정확한 제목은 원문 링크를 보세요.
- 상태 칸: ⬜ 안 풂 · ✅ 풂 — 풀고 나면 직접 바꿔 주세요.

## 목차

- [SQL 인젝션](#sql-injection) (18)
- [크로스 사이트 스크립팅 (XSS)](#xss) (30)
- [크로스 사이트 요청 위조 (CSRF)](#csrf) (11)
- [클릭재킹](#clickjacking) (5)
- [DOM 기반 취약점](#dom-based) (7)
- [교차 출처 리소스 공유 (CORS)](#cors) (3)
- [XML 외부 엔티티 (XXE) 인젝션](#xxe) (9)
- [서버 측 요청 위조 (SSRF)](#ssrf) (7)
- [HTTP 요청 스머글링](#request-smuggling) (22)
- [OS 명령어 인젝션](#os-command-injection) (5)
- [서버 측 템플릿 인젝션 (SSTI)](#ssti) (7)
- [경로 순회](#path-traversal) (6)
- [접근 통제 취약점](#access-control) (13)
- [인증 취약점](#authentication) (14)
- [WebSocket](#websockets) (2)
- [웹 캐시 포이즈닝](#web-cache-poisoning) (13)
- [안전하지 않은 역직렬화](#deserialization) (10)
- [정보 노출](#information-disclosure) (5)
- [비즈니스 로직 취약점](#business-logic) (12)
- [HTTP Host 헤더 공격](#host-header) (7)
- [OAuth 인증](#oauth) (6)
- [파일 업로드 취약점](#file-upload) (7)
- [JWT 공격](#jwt) (8)
- [필수 스킬](#essential-skills) (2)
- [프로토타입 오염](#prototype-pollution) (10)
- [GraphQL API 취약점](#graphql) (5)
- [경쟁 상태 (Race condition)](#race-conditions) (6)
- [NoSQL 인젝션](#nosql-injection) (4)
- [API 테스트](#api-testing) (5)
- [웹 LLM 공격](#llm-attacks) (8)
- [웹 캐시 디셉션](#web-cache-deception) (5)
- [MCP 서버 취약점](#mcp-server) (6)

<a id="sql-injection"></a>
## SQL 인젝션

원문 주제: SQL injection · 노트: [notes/01-sql-injection](notes/01-sql-injection/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | WHERE 절의 SQL 인젝션 취약점으로 숨겨진 데이터 조회하기 | [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data) |
| ⬜ | 🟢 초급 | SQL 인젝션 취약점으로 로그인 우회하기 | [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass) |
| ⬜ | 🟡 중급 | SQL 인젝션 공격: Oracle에서 데이터베이스 종류와 버전 조회하기 | [SQL injection attack, querying the database type and version on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle) |
| ⬜ | 🟡 중급 | SQL 인젝션 공격: MySQL·Microsoft에서 데이터베이스 종류와 버전 조회하기 | [SQL injection attack, querying the database type and version on MySQL and Microsoft](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft) |
| ⬜ | 🟡 중급 | SQL 인젝션 공격: Oracle 외 데이터베이스에서 DB 내용 나열하기 | [SQL injection attack, listing the database contents on non-Oracle databases](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle) |
| ⬜ | 🟡 중급 | SQL 인젝션 공격: Oracle에서 DB 내용 나열하기 | [SQL injection attack, listing the database contents on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-oracle) |
| ⬜ | 🟡 중급 | SQL 인젝션 UNION 공격: 쿼리가 반환하는 컬럼 수 알아내기 | [SQL injection UNION attack, determining the number of columns returned by the query](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns) |
| ⬜ | 🟡 중급 | SQL 인젝션 UNION 공격: 텍스트를 담는 컬럼 찾기 | [SQL injection UNION attack, finding a column containing text](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text) |
| ⬜ | 🟡 중급 | SQL 인젝션 UNION 공격: 다른 테이블의 데이터 가져오기 | [SQL injection UNION attack, retrieving data from other tables](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables) |
| ⬜ | 🟡 중급 | SQL 인젝션 UNION 공격: 한 컬럼에 여러 값 담아 가져오기 | [SQL injection UNION attack, retrieving multiple values in a single column](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column) |
| ⬜ | 🟡 중급 | 조건부 응답을 이용한 Blind SQL 인젝션 | [Blind SQL injection with conditional responses](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses) |
| ⬜ | 🟡 중급 | 조건부 에러를 이용한 Blind SQL 인젝션 | [Blind SQL injection with conditional errors](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-errors) |
| ⬜ | 🟡 중급 | 에러 메시지가 보이는 에러 기반 SQL 인젝션 | [Visible error-based SQL injection](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based) |
| ⬜ | 🟡 중급 | 시간 지연을 이용한 Blind SQL 인젝션 | [Blind SQL injection with time delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays) |
| ⬜ | 🟡 중급 | 시간 지연으로 정보를 빼내는 Blind SQL 인젝션 | [Blind SQL injection with time delays and information retrieval](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays-info-retrieval) |
| ⬜ | 🟡 중급 | OOB(Out-of-band) 상호작용을 이용한 Blind SQL 인젝션 | [Blind SQL injection with out-of-band interaction](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band) |
| ⬜ | 🟡 중급 | OOB로 데이터를 유출하는 Blind SQL 인젝션 | [Blind SQL injection with out-of-band data exfiltration](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration) |
| ⬜ | 🟡 중급 | XML 인코딩으로 필터를 우회하는 SQL 인젝션 | [SQL injection with filter bypass via XML encoding](https://portswigger.net/web-security/sql-injection/lab-sql-injection-with-filter-bypass-via-xml-encoding) |

<a id="xss"></a>
## 크로스 사이트 스크립팅 (XSS)

원문 주제: Cross-site scripting · 노트: [notes/02-xss](notes/02-xss/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 아무것도 인코딩되지 않은 HTML 컨텍스트의 Reflected XSS | [Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded) |
| ⬜ | 🟢 초급 | 아무것도 인코딩되지 않은 HTML 컨텍스트의 Stored XSS | [Stored XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded) |
| ⬜ | 🟢 초급 | source가 location.search이고 sink가 document.write인 DOM XSS | [DOM XSS in document.write sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink) |
| ⬜ | 🟢 초급 | source가 location.search이고 sink가 innerHTML인 DOM XSS | [DOM XSS in innerHTML sink using source location.search](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink) |
| ⬜ | 🟢 초급 | location.search source와 jQuery 앵커 href 속성 sink의 DOM XSS | [DOM XSS in jQuery anchor href attribute sink using location.search source](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink) |
| ⬜ | 🟢 초급 | hashchange 이벤트와 jQuery 셀렉터 sink의 DOM XSS | [DOM XSS in jQuery selector sink using a hashchange event](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event) |
| ⬜ | 🟢 초급 | 꺾쇠괄호가 HTML 인코딩된 속성 안의 Reflected XSS | [Reflected XSS into attribute with angle brackets HTML-encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded) |
| ⬜ | 🟢 초급 | 큰따옴표가 HTML 인코딩된 앵커 href 속성 안의 Stored XSS | [Stored XSS into anchor href attribute with double quotes HTML-encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded) |
| ⬜ | 🟢 초급 | 꺾쇠괄호가 HTML 인코딩된 JavaScript 문자열 안의 Reflected XSS | [Reflected XSS into a JavaScript string with angle brackets HTML encoded](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded) |
| ⬜ | 🟡 중급 | select 요소 안에서 location.search source와 document.write sink를 쓰는 DOM XSS | [DOM XSS in document.write sink using source location.search inside a select element](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element) |
| ⬜ | 🟡 중급 | 꺾쇠괄호와 큰따옴표가 HTML 인코딩된 AngularJS 표현식의 DOM XSS | [DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression) |
| ⬜ | 🟡 중급 | Reflected DOM XSS | [Reflected DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected) |
| ⬜ | 🟡 중급 | Stored DOM XSS | [Stored DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored) |
| ⬜ | 🟡 중급 | 대부분의 태그와 속성이 차단된 HTML 컨텍스트의 Reflected XSS | [Reflected XSS into HTML context with most tags and attributes blocked](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked) |
| ⬜ | 🟡 중급 | 커스텀 태그 외 모든 태그가 차단된 HTML 컨텍스트의 Reflected XSS | [Reflected XSS into HTML context with all tags blocked except custom ones](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked) |
| ⬜ | 🟡 중급 | 일부 SVG 마크업이 허용된 Reflected XSS | [Reflected XSS with some SVG markup allowed](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed) |
| ⬜ | 🟡 중급 | canonical link 태그 안의 Reflected XSS | [Reflected XSS in canonical link tag](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag) |
| ⬜ | 🟡 중급 | 작은따옴표와 백슬래시가 이스케이프된 JavaScript 문자열 안의 Reflected XSS | [Reflected XSS into a JavaScript string with single quote and backslash escaped](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped) |
| ⬜ | 🟡 중급 | 꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표는 이스케이프된 JavaScript 문자열 안의 Reflected XSS | [Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped) |
| ⬜ | 🟡 중급 | 꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표·백슬래시는 이스케이프된 onclick 이벤트 안의 Stored XSS | [Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped) |
| ⬜ | 🟡 중급 | 꺾쇠괄호·따옴표·백슬래시·백틱이 유니코드 이스케이프된 템플릿 리터럴 안의 Reflected XSS | [Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped) |
| ⬜ | 🟡 중급 | XSS로 쿠키 탈취하기 | [Exploiting cross-site scripting to steal cookies](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-stealing-cookies) |
| ⬜ | 🟡 중급 | XSS로 비밀번호 가로채기 | [Exploiting cross-site scripting to capture passwords](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords) |
| ⬜ | 🟡 중급 | XSS로 CSRF 방어 우회하기 | [Exploiting XSS to bypass CSRF defenses](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-perform-csrf) |
| ⬜ | 🔴 고급 | 문자열 없이 AngularJS 샌드박스를 탈출하는 Reflected XSS | [Reflected XSS with AngularJS sandbox escape without strings](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings) |
| ⬜ | 🔴 고급 | AngularJS 샌드박스 탈출과 CSP가 있는 Reflected XSS | [Reflected XSS with AngularJS sandbox escape and CSP](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp) |
| ⬜ | 🔴 고급 | 이벤트 핸들러와 href 속성이 차단된 Reflected XSS | [Reflected XSS with event handlers and href attributes blocked](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked) |
| ⬜ | 🔴 고급 | 일부 문자가 차단된 JavaScript URL 안의 Reflected XSS | [Reflected XSS in a JavaScript URL with some characters blocked](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked) |
| ⬜ | 🟡 중급 | 매우 엄격한 CSP로 보호된 Reflected XSS: dangling markup 공격 | [Reflected XSS protected by very strict CSP, with dangling markup attack](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack) |
| ⬜ | 🔴 고급 | CSP로 보호된 Reflected XSS: CSP 우회 | [Reflected XSS protected by CSP, with CSP bypass](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass) |

<a id="csrf"></a>
## 크로스 사이트 요청 위조 (CSRF)

원문 주제: Cross-site request forgery (CSRF) · 노트: [notes/03-csrf](notes/03-csrf/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 방어가 전혀 없는 CSRF 취약점 | [CSRF vulnerability with no defenses](https://portswigger.net/web-security/csrf/lab-no-defenses) |
| ⬜ | 🟡 중급 | 토큰 검증이 요청 메서드에 따라 달라지는 CSRF | [CSRF where token validation depends on request method](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method) |
| ⬜ | 🟡 중급 | 토큰 검증이 토큰 존재 여부에 따라 달라지는 CSRF | [CSRF where token validation depends on token being present](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present) |
| ⬜ | 🟡 중급 | 토큰이 사용자 세션에 묶이지 않은 CSRF | [CSRF where token is not tied to user session](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session) |
| ⬜ | 🟡 중급 | 토큰이 세션이 아닌 쿠키에 묶인 CSRF | [CSRF where token is tied to non-session cookie](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie) |
| ⬜ | 🟡 중급 | 토큰이 쿠키에 그대로 복제된 CSRF | [CSRF where token is duplicated in cookie](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-duplicated-in-cookie) |
| ⬜ | 🟡 중급 | 메서드 오버라이드로 SameSite Lax 우회하기 | [SameSite Lax bypass via method override](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-lax-bypass-via-method-override) |
| ⬜ | 🟡 중급 | 클라이언트 측 리다이렉트로 SameSite Strict 우회하기 | [SameSite Strict bypass via client-side redirect](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect) |
| ⬜ | 🟡 중급 | 형제(sibling) 도메인으로 SameSite Strict 우회하기 | [SameSite Strict bypass via sibling domain](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-sibling-domain) |
| ⬜ | 🟡 중급 | Referer 검증이 헤더 존재 여부에 따라 달라지는 CSRF | [CSRF where Referer validation depends on header being present](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present) |
| ⬜ | 🟡 중급 | Referer 검증이 허술한 CSRF | [CSRF with broken Referer validation](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-broken) |

<a id="clickjacking"></a>
## 클릭재킹

원문 주제: Clickjacking · 노트: [notes/04-clickjacking](notes/04-clickjacking/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | CSRF 토큰으로 보호된 기본 클릭재킹 | [Basic clickjacking with CSRF token protection](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected) |
| ⬜ | 🟢 초급 | URL 파라미터로 폼 입력값을 미리 채우는 클릭재킹 | [Clickjacking with form input data prefilled from a URL parameter](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input) |
| ⬜ | 🟢 초급 | frame buster 스크립트가 있는 클릭재킹 | [Clickjacking with a frame buster script](https://portswigger.net/web-security/clickjacking/lab-frame-buster-script) |
| ⬜ | 🟡 중급 | 클릭재킹으로 DOM 기반 XSS 유발하기 | [Exploiting clickjacking vulnerability to trigger DOM-based XSS](https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss) |
| ⬜ | 🟡 중급 | 여러 단계로 이루어진 클릭재킹 | [Multistep clickjacking](https://portswigger.net/web-security/clickjacking/lab-multistep) |

<a id="dom-based"></a>
## DOM 기반 취약점

원문 주제: DOM-based vulnerabilities · 노트: [notes/05-dom-based](notes/05-dom-based/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | 웹 메시지를 이용한 DOM XSS | [DOM XSS using web messages](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages) |
| ⬜ | 🟡 중급 | 웹 메시지와 JavaScript URL을 이용한 DOM XSS | [DOM XSS using web messages and a JavaScript URL](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url) |
| ⬜ | 🟡 중급 | 웹 메시지와 JSON.parse를 이용한 DOM XSS | [DOM XSS using web messages and JSON.parse](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse) |
| ⬜ | 🟡 중급 | DOM 기반 오픈 리다이렉션 | [DOM-based open redirection](https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection) |
| ⬜ | 🟡 중급 | DOM 기반 쿠키 조작 | [DOM-based cookie manipulation](https://portswigger.net/web-security/dom-based/cookie-manipulation/lab-dom-cookie-manipulation) |
| ⬜ | 🔴 고급 | DOM clobbering으로 XSS 가능하게 만들기 | [Exploiting DOM clobbering to enable XSS](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-xss-exploiting-dom-clobbering) |
| ⬜ | 🔴 고급 | DOM 속성을 clobbering해서 HTML 필터 우회하기 | [Clobbering DOM attributes to bypass HTML filters](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters) |

<a id="cors"></a>
## 교차 출처 리소스 공유 (CORS)

원문 주제: Cross-origin resource sharing (CORS) · 노트: [notes/06-cors](notes/06-cors/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | Origin을 그대로 반사하는 기본 CORS 취약점 | [CORS vulnerability with basic origin reflection](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack) |
| ⬜ | 🟢 초급 | null origin을 신뢰하는 CORS 취약점 | [CORS vulnerability with trusted null origin](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack) |
| ⬜ | 🟡 중급 | 안전하지 않은 프로토콜을 신뢰하는 CORS 취약점 | [CORS vulnerability with trusted insecure protocols](https://portswigger.net/web-security/cors/lab-breaking-https-attack) |

<a id="xxe"></a>
## XML 외부 엔티티 (XXE) 인젝션

원문 주제: XML external entity (XXE) injection · 노트: [notes/07-xxe](notes/07-xxe/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 외부 엔티티로 파일을 읽어오는 XXE | [Exploiting XXE using external entities to retrieve files](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files) |
| ⬜ | 🟢 초급 | XXE로 SSRF 공격하기 | [Exploiting XXE to perform SSRF attacks](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf) |
| ⬜ | 🟡 중급 | OOB 상호작용을 이용한 Blind XXE | [Blind XXE with out-of-band interaction](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction) |
| ⬜ | 🟡 중급 | XML 파라미터 엔티티와 OOB 상호작용을 이용한 Blind XXE | [Blind XXE with out-of-band interaction via XML parameter entities](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities) |
| ⬜ | 🟡 중급 | 악성 외부 DTD로 데이터를 유출하는 Blind XXE | [Exploiting blind XXE to exfiltrate data using a malicious external DTD](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration) |
| ⬜ | 🟡 중급 | 에러 메시지로 데이터를 가져오는 Blind XXE | [Exploiting blind XXE to retrieve data via error messages](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-data-retrieval-via-error-messages) |
| ⬜ | 🟡 중급 | XInclude로 파일 읽어오기 | [Exploiting XInclude to retrieve files](https://portswigger.net/web-security/xxe/lab-xinclude-attack) |
| ⬜ | 🟡 중급 | 이미지 파일 업로드를 통한 XXE | [Exploiting XXE via image file upload](https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload) |
| ⬜ | 🔴 고급 | 로컬 DTD를 재활용해 데이터를 가져오는 XXE | [Exploiting XXE to retrieve data by repurposing a local DTD](https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd) |

<a id="ssrf"></a>
## 서버 측 요청 위조 (SSRF)

원문 주제: Server-side request forgery (SSRF) · 노트: [notes/08-ssrf](notes/08-ssrf/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 로컬 서버를 대상으로 한 기본 SSRF | [Basic SSRF against the local server](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) |
| ⬜ | 🟢 초급 | 다른 백엔드 시스템을 대상으로 한 기본 SSRF | [Basic SSRF against another back-end system](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system) |
| ⬜ | 🟡 중급 | OOB 탐지를 이용한 Blind SSRF | [Blind SSRF with out-of-band detection](https://portswigger.net/web-security/ssrf/blind/lab-out-of-band-detection) |
| ⬜ | 🟡 중급 | 블랙리스트 기반 입력 필터가 있는 SSRF | [SSRF with blacklist-based input filter](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter) |
| ⬜ | 🟡 중급 | 오픈 리다이렉션 취약점으로 필터를 우회하는 SSRF | [SSRF with filter bypass via open redirection vulnerability](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection) |
| ⬜ | 🔴 고급 | Shellshock을 이용한 Blind SSRF | [Blind SSRF with Shellshock exploitation](https://portswigger.net/web-security/ssrf/blind/lab-shellshock-exploitation) |
| ⬜ | 🔴 고급 | 화이트리스트 기반 입력 필터가 있는 SSRF | [SSRF with whitelist-based input filter](https://portswigger.net/web-security/ssrf/lab-ssrf-with-whitelist-filter) |

<a id="request-smuggling"></a>
## HTTP 요청 스머글링

원문 주제: HTTP request smuggling · 노트: [notes/09-request-smuggling](notes/09-request-smuggling/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | HTTP 요청 스머글링: 응답 차이로 CL.TE 취약점 확인하기 | [HTTP request smuggling, confirming a CL.TE vulnerability via differential responses](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-cl-te-via-differential-responses) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링: 응답 차이로 TE.CL 취약점 확인하기 | [HTTP request smuggling, confirming a TE.CL vulnerability via differential responses](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (CL.TE) | [Exploiting HTTP request smuggling to bypass front-end security controls, CL.TE vulnerability](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (TE.CL) | [Exploiting HTTP request smuggling to bypass front-end security controls, TE.CL vulnerability](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-te-cl) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링으로 프론트엔드의 요청 재작성 내용 알아내기 | [Exploiting HTTP request smuggling to reveal front-end request rewriting](https://portswigger.net/web-security/request-smuggling/exploiting/lab-reveal-front-end-request-rewriting) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링으로 다른 사용자의 요청 가로채기 | [Exploiting HTTP request smuggling to capture other users' requests](https://portswigger.net/web-security/request-smuggling/exploiting/lab-capture-other-users-requests) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링으로 Reflected XSS 전달하기 | [Exploiting HTTP request smuggling to deliver reflected XSS](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss) |
| ⬜ | 🟡 중급 | H2.TE 요청 스머글링을 통한 응답 큐 오염 | [Response queue poisoning via H2.TE request smuggling](https://portswigger.net/web-security/request-smuggling/advanced/response-queue-poisoning/lab-request-smuggling-h2-response-queue-poisoning-via-te-request-smuggling) |
| ⬜ | 🟡 중급 | H2.CL 요청 스머글링 | [H2.CL request smuggling](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-cl-request-smuggling) |
| ⬜ | 🟡 중급 | CRLF 인젝션을 통한 HTTP/2 요청 스머글링 | [HTTP/2 request smuggling via CRLF injection](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-smuggling-via-crlf-injection) |
| ⬜ | 🟡 중급 | CRLF 인젝션을 통한 HTTP/2 요청 분할 | [HTTP/2 request splitting via CRLF injection](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-splitting-via-crlf-injection) |
| ⬜ | 🔴 고급 | 0.CL 요청 스머글링 | [0.CL request smuggling](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-0cl-request-smuggling) |
| ⬜ | 🟡 중급 | CL.0 요청 스머글링 | [CL.0 request smuggling](https://portswigger.net/web-security/request-smuggling/browser/cl-0/lab-cl-0-request-smuggling) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링: 기본 CL.TE 취약점 | [HTTP request smuggling, basic CL.TE vulnerability](https://portswigger.net/web-security/request-smuggling/lab-basic-cl-te) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링: 기본 TE.CL 취약점 | [HTTP request smuggling, basic TE.CL vulnerability](https://portswigger.net/web-security/request-smuggling/lab-basic-te-cl) |
| ⬜ | 🟡 중급 | HTTP 요청 스머글링: TE 헤더 난독화하기 | [HTTP request smuggling, obfuscating the TE header](https://portswigger.net/web-security/request-smuggling/lab-obfuscating-te-header) |
| ⬜ | 🔴 고급 | HTTP 요청 스머글링으로 웹 캐시 포이즈닝하기 | [Exploiting HTTP request smuggling to perform web cache poisoning](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-poisoning) |
| ⬜ | 🔴 고급 | HTTP 요청 스머글링으로 웹 캐시 디셉션하기 | [Exploiting HTTP request smuggling to perform web cache deception](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-deception) |
| ⬜ | 🔴 고급 | HTTP/2 요청 터널링으로 접근 통제 우회하기 | [Bypassing access controls via HTTP/2 request tunnelling](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling) |
| ⬜ | 🔴 고급 | HTTP/2 요청 터널링을 통한 웹 캐시 포이즈닝 | [Web cache poisoning via HTTP/2 request tunnelling](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-web-cache-poisoning-via-request-tunnelling) |
| ⬜ | 🔴 고급 | 클라이언트 측 디싱크(desync) | [Client-side desync](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync) |
| ⬜ | 🔴 고급 | 서버 측 일시정지(pause) 기반 요청 스머글링 | [Server-side pause-based request smuggling](https://portswigger.net/web-security/request-smuggling/browser/pause-based-desync/lab-server-side-pause-based-request-smuggling) |

<a id="os-command-injection"></a>
## OS 명령어 인젝션

원문 주제: OS command injection · 노트: [notes/10-os-command-injection](notes/10-os-command-injection/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | OS 명령어 인젝션: 단순한 경우 | [OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple) |
| ⬜ | 🟡 중급 | 시간 지연을 이용한 Blind OS 명령어 인젝션 | [Blind OS command injection with time delays](https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays) |
| ⬜ | 🟡 중급 | 출력 리다이렉션을 이용한 Blind OS 명령어 인젝션 | [Blind OS command injection with output redirection](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection) |
| ⬜ | 🟡 중급 | OOB 상호작용을 이용한 Blind OS 명령어 인젝션 | [Blind OS command injection with out-of-band interaction](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band) |
| ⬜ | 🟡 중급 | OOB로 데이터를 유출하는 Blind OS 명령어 인젝션 | [Blind OS command injection with out-of-band data exfiltration](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band-data-exfiltration) |

<a id="ssti"></a>
## 서버 측 템플릿 인젝션 (SSTI)

원문 주제: Server-side template injection · 노트: [notes/11-ssti](notes/11-ssti/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | 기본 서버 측 템플릿 인젝션 | [Basic server-side template injection](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic) |
| ⬜ | 🟡 중급 | 기본 서버 측 템플릿 인젝션 (코드 컨텍스트) | [Basic server-side template injection (code context)](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic-code-context) |
| ⬜ | 🟡 중급 | 문서를 참고한 서버 측 템플릿 인젝션 | [Server-side template injection using documentation](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-using-documentation) |
| ⬜ | 🟡 중급 | 공개된 익스플로잇이 있는 낯선 언어의 서버 측 템플릿 인젝션 | [Server-side template injection in an unknown language with a documented exploit](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit) |
| ⬜ | 🟡 중급 | 사용자 제공 객체로 정보가 노출되는 서버 측 템플릿 인젝션 | [Server-side template injection with information disclosure via user-supplied objects](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects) |
| ⬜ | 🔴 고급 | 샌드박스 환경의 서버 측 템플릿 인젝션 | [Server-side template injection in a sandboxed environment](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment) |
| ⬜ | 🔴 고급 | 커스텀 익스플로잇을 쓰는 서버 측 템플릿 인젝션 | [Server-side template injection with a custom exploit](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-a-custom-exploit) |

<a id="path-traversal"></a>
## 경로 순회

원문 주제: Path traversal · 노트: [notes/12-path-traversal](notes/12-path-traversal/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 파일 경로 순회: 단순한 경우 | [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple) |
| ⬜ | 🟡 중급 | 파일 경로 순회: 순회 문자열이 차단될 때 절대 경로로 우회 | [File path traversal, traversal sequences blocked with absolute path bypass](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass) |
| ⬜ | 🟡 중급 | 파일 경로 순회: 순회 문자열이 비재귀적으로 제거될 때 | [File path traversal, traversal sequences stripped non-recursively](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively) |
| ⬜ | 🟡 중급 | 파일 경로 순회: 불필요한 URL 디코딩으로 순회 문자열이 제거될 때 | [File path traversal, traversal sequences stripped with superfluous URL-decode](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode) |
| ⬜ | 🟡 중급 | 파일 경로 순회: 경로 시작 부분을 검증할 때 | [File path traversal, validation of start of path](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path) |
| ⬜ | 🟡 중급 | 파일 경로 순회: 확장자 검증을 널 바이트로 우회 | [File path traversal, validation of file extension with null byte bypass](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass) |

<a id="access-control"></a>
## 접근 통제 취약점

원문 주제: Access control vulnerabilities · 노트: [notes/13-access-control](notes/13-access-control/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 보호되지 않은 관리자 기능 | [Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) |
| ⬜ | 🟢 초급 | 예측하기 어려운 URL에 있는 보호되지 않은 관리자 기능 | [Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) |
| ⬜ | 🟢 초급 | 요청 파라미터로 제어되는 사용자 권한(role) | [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) |
| ⬜ | 🟢 초급 | 사용자 프로필에서 수정할 수 있는 사용자 권한(role) | [User role can be modified in user profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile) |
| ⬜ | 🟢 초급 | 요청 파라미터로 제어되는 사용자 ID | [User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter) |
| ⬜ | 🟢 초급 | 요청 파라미터로 제어되는 사용자 ID (예측 불가능한 ID) | [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) |
| ⬜ | 🟢 초급 | 요청 파라미터로 제어되는 사용자 ID: 리다이렉트로 데이터 유출 | [User ID controlled by request parameter with data leakage in redirect](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) |
| ⬜ | 🟢 초급 | 요청 파라미터로 제어되는 사용자 ID: 비밀번호 노출 | [User ID controlled by request parameter with password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) |
| ⬜ | 🟢 초급 | 안전하지 않은 직접 객체 참조(IDOR) | [Insecure direct object references](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references) |
| ⬜ | 🟡 중급 | 우회할 수 있는 URL 기반 접근 통제 | [URL-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented) |
| ⬜ | 🟡 중급 | 우회할 수 있는 메서드 기반 접근 통제 | [Method-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented) |
| ⬜ | 🟡 중급 | 한 단계에만 접근 통제가 없는 다단계 프로세스 | [Multi-step process with no access control on one step](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step) |
| ⬜ | 🟡 중급 | Referer 기반 접근 통제 | [Referer-based access control](https://portswigger.net/web-security/access-control/lab-referer-based-access-control) |

<a id="authentication"></a>
## 인증 취약점

원문 주제: Authentication · 노트: [notes/14-authentication](notes/14-authentication/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 응답 차이로 사용자명 알아내기 | [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) |
| ⬜ | 🟢 초급 | 간단한 2FA 우회 | [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) |
| ⬜ | 🟢 초급 | 비밀번호 재설정 로직 결함 | [Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic) |
| ⬜ | 🟡 중급 | 미묘한 응답 차이로 사용자명 알아내기 | [Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses) |
| ⬜ | 🟡 중급 | 응답 시간으로 사용자명 알아내기 | [Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing) |
| ⬜ | 🟡 중급 | 허술한 무차별 대입 방어: IP 차단 | [Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block) |
| ⬜ | 🟡 중급 | 계정 잠금으로 사용자명 알아내기 | [Username enumeration via account lock](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock) |
| ⬜ | 🟡 중급 | 2FA 로직 결함 | [2FA broken logic](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic) |
| ⬜ | 🟡 중급 | 로그인 유지(stay-logged-in) 쿠키 무차별 대입하기 | [Brute-forcing a stay-logged-in cookie](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie) |
| ⬜ | 🟡 중급 | 오프라인 비밀번호 크래킹 | [Offline password cracking](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking) |
| ⬜ | 🟡 중급 | 미들웨어를 통한 비밀번호 재설정 포이즈닝 | [Password reset poisoning via middleware](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware) |
| ⬜ | 🟡 중급 | 비밀번호 변경 기능으로 비밀번호 무차별 대입하기 | [Password brute-force via password change](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change) |
| ⬜ | 🔴 고급 | 허술한 무차별 대입 방어: 요청 하나에 여러 자격 증명 | [Broken brute-force protection, multiple credentials per request](https://portswigger.net/web-security/authentication/password-based/lab-broken-brute-force-protection-multiple-credentials-per-request) |
| ⬜ | 🔴 고급 | 무차별 대입으로 2FA 우회하기 | [2FA bypass using a brute-force attack](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack) |

<a id="websockets"></a>
## WebSocket

원문 주제: WebSockets · 노트: [notes/15-websockets](notes/15-websockets/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | WebSocket 메시지를 조작해 취약점 공격하기 | [Manipulating WebSocket messages to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities) |
| ⬜ | 🟡 중급 | WebSocket 핸드셰이크를 조작해 취약점 공격하기 | [Manipulating the WebSocket handshake to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities) |

<a id="web-cache-poisoning"></a>
## 웹 캐시 포이즈닝

원문 주제: Web cache poisoning · 노트: [notes/16-web-cache-poisoning](notes/16-web-cache-poisoning/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | 캐시 키에 없는 헤더를 이용한 웹 캐시 포이즈닝 | [Web cache poisoning with an unkeyed header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header) |
| ⬜ | 🟡 중급 | 캐시 키에 없는 쿠키를 이용한 웹 캐시 포이즈닝 | [Web cache poisoning with an unkeyed cookie](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-cookie) |
| ⬜ | 🟡 중급 | 여러 헤더를 이용한 웹 캐시 포이즈닝 | [Web cache poisoning with multiple headers](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers) |
| ⬜ | 🟡 중급 | 알 수 없는 헤더를 이용한 표적 웹 캐시 포이즈닝 | [Targeted web cache poisoning using an unknown header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header) |
| ⬜ | 🟡 중급 | 캐시 키에 없는 쿼리 문자열을 이용한 웹 캐시 포이즈닝 | [Web cache poisoning via an unkeyed query string](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query) |
| ⬜ | 🟡 중급 | 캐시 키에 없는 쿼리 파라미터를 이용한 웹 캐시 포이즈닝 | [Web cache poisoning via an unkeyed query parameter](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-param) |
| ⬜ | 🟡 중급 | 파라미터 클로킹(cloaking) | [Parameter cloaking](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-param-cloaking) |
| ⬜ | 🟡 중급 | fat GET 요청을 이용한 웹 캐시 포이즈닝 | [Web cache poisoning via a fat GET request](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-fat-get) |
| ⬜ | 🟡 중급 | URL 정규화 | [URL normalization](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization) |
| ⬜ | 🔴 고급 | 캐시 조건이 엄격한 캐시에서 웹 캐시 포이즈닝으로 DOM 취약점 공격하기 | [Web cache poisoning to exploit a DOM vulnerability via a cache with strict cacheability criteria](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria) |
| ⬜ | 🔴 고급 | 여러 웹 캐시 포이즈닝 취약점 조합하기 | [Combining web cache poisoning vulnerabilities](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities) |
| ⬜ | 🔴 고급 | 캐시 키 인젝션 | [Cache key injection](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-cache-key-injection) |
| ⬜ | 🔴 고급 | 내부 캐시 포이즈닝 | [Internal cache poisoning](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-internal) |

<a id="deserialization"></a>
## 안전하지 않은 역직렬화

원문 주제: Insecure deserialization · 노트: [notes/17-deserialization](notes/17-deserialization/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 직렬화된 객체 수정하기 | [Modifying serialized objects](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects) |
| ⬜ | 🟡 중급 | 직렬화된 데이터 타입 수정하기 | [Modifying serialized data types](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-data-types) |
| ⬜ | 🟡 중급 | 애플리케이션 기능을 이용한 안전하지 않은 역직렬화 공격 | [Using application functionality to exploit insecure deserialization](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-application-functionality-to-exploit-insecure-deserialization) |
| ⬜ | 🟡 중급 | PHP의 임의 객체 인젝션 | [Arbitrary object injection in PHP](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php) |
| ⬜ | 🟡 중급 | Apache Commons를 이용한 Java 역직렬화 공격 | [Exploiting Java deserialization with Apache Commons](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-java-deserialization-with-apache-commons) |
| ⬜ | 🟡 중급 | 미리 만들어진 가젯 체인을 이용한 PHP 역직렬화 공격 | [Exploiting PHP deserialization with a pre-built gadget chain](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-php-deserialization-with-a-pre-built-gadget-chain) |
| ⬜ | 🟡 중급 | 공개된 가젯 체인을 이용한 Ruby 역직렬화 공격 | [Exploiting Ruby deserialization using a documented gadget chain](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-ruby-deserialization-using-a-documented-gadget-chain) |
| ⬜ | 🔴 고급 | Java 역직렬화용 커스텀 가젯 체인 만들기 | [Developing a custom gadget chain for Java deserialization](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization) |
| ⬜ | 🔴 고급 | PHP 역직렬화용 커스텀 가젯 체인 만들기 | [Developing a custom gadget chain for PHP deserialization](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization) |
| ⬜ | 🔴 고급 | PHAR 역직렬화로 커스텀 가젯 체인 실행하기 | [Using PHAR deserialization to deploy a custom gadget chain](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-phar-deserialization-to-deploy-a-custom-gadget-chain) |

<a id="information-disclosure"></a>
## 정보 노출

원문 주제: Information disclosure · 노트: [notes/18-information-disclosure](notes/18-information-disclosure/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 에러 메시지를 통한 정보 노출 | [Information disclosure in error messages](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages) |
| ⬜ | 🟢 초급 | 디버그 페이지를 통한 정보 노출 | [Information disclosure on debug page](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page) |
| ⬜ | 🟢 초급 | 백업 파일을 통한 소스 코드 노출 | [Source code disclosure via backup files](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files) |
| ⬜ | 🟢 초급 | 정보 노출을 이용한 인증 우회 | [Authentication bypass via information disclosure](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass) |
| ⬜ | 🟡 중급 | 버전 관리 기록을 통한 정보 노출 | [Information disclosure in version control history](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history) |

<a id="business-logic"></a>
## 비즈니스 로직 취약점

원문 주제: Business logic vulnerabilities · 노트: [notes/19-business-logic](notes/19-business-logic/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 클라이언트 측 통제를 과도하게 신뢰함 | [Excessive trust in client-side controls](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls) |
| ⬜ | 🟢 초급 | 고수준(high-level) 로직 취약점 | [High-level logic vulnerability](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level) |
| ⬜ | 🟢 초급 | 일관성 없는 보안 통제 | [Inconsistent security controls](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls) |
| ⬜ | 🟢 초급 | 비즈니스 규칙을 허술하게 적용함 | [Flawed enforcement of business rules](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules) |
| ⬜ | 🟡 중급 | 저수준(low-level) 로직 결함 | [Low-level logic flaw](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-low-level) |
| ⬜ | 🟡 중급 | 예외적인 입력을 일관성 없이 처리함 | [Inconsistent handling of exceptional input](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input) |
| ⬜ | 🟡 중급 | 이중 용도 엔드포인트의 허술한 분리 | [Weak isolation on dual-use endpoint](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-weak-isolation-on-dual-use-endpoint) |
| ⬜ | 🟡 중급 | 불충분한 워크플로 검증 | [Insufficient workflow validation](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation) |
| ⬜ | 🟡 중급 | 결함 있는 상태 머신을 이용한 인증 우회 | [Authentication bypass via flawed state machine](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine) |
| ⬜ | 🟡 중급 | 무한으로 돈을 버는 로직 결함 | [Infinite money logic flaw](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-infinite-money) |
| ⬜ | 🟡 중급 | 암호화 오라클을 이용한 인증 우회 | [Authentication bypass via encryption oracle](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle) |
| ⬜ | 🔴 고급 | 이메일 주소 파싱 차이로 접근 통제 우회하기 | [Bypassing access controls using email address parsing discrepancies](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-bypassing-access-controls-using-email-address-parsing-discrepancies) |

<a id="host-header"></a>
## HTTP Host 헤더 공격

원문 주제: HTTP Host header attacks · 노트: [notes/20-host-header](notes/20-host-header/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 기본 비밀번호 재설정 포이즈닝 | [Basic password reset poisoning](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-basic-password-reset-poisoning) |
| ⬜ | 🟢 초급 | Host 헤더를 이용한 인증 우회 | [Host header authentication bypass](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass) |
| ⬜ | 🟡 중급 | 모호한 요청을 이용한 웹 캐시 포이즈닝 | [Web cache poisoning via ambiguous requests](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-web-cache-poisoning-via-ambiguous-requests) |
| ⬜ | 🟡 중급 | 라우팅 기반 SSRF | [Routing-based SSRF](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf) |
| ⬜ | 🟡 중급 | 결함 있는 요청 파싱을 이용한 SSRF | [SSRF via flawed request parsing](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing) |
| ⬜ | 🟡 중급 | 연결 상태 공격으로 Host 검증 우회하기 | [Host validation bypass via connection state attack](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack) |
| ⬜ | 🔴 고급 | dangling markup을 이용한 비밀번호 재설정 포이즈닝 | [Password reset poisoning via dangling markup](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-password-reset-poisoning-via-dangling-markup) |

<a id="oauth"></a>
## OAuth 인증

원문 주제: OAuth authentication · 노트: [notes/21-oauth](notes/21-oauth/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | OAuth implicit flow를 이용한 인증 우회 | [Authentication bypass via OAuth implicit flow](https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow) |
| ⬜ | 🟡 중급 | OpenID 동적 클라이언트 등록을 이용한 SSRF | [SSRF via OpenID dynamic client registration](https://portswigger.net/web-security/oauth/openid/lab-oauth-ssrf-via-openid-dynamic-client-registration) |
| ⬜ | 🟡 중급 | OAuth 프로필 강제 연결 | [Forced OAuth profile linking](https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking) |
| ⬜ | 🟡 중급 | redirect_uri를 이용한 OAuth 계정 탈취 | [OAuth account hijacking via redirect_uri](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri) |
| ⬜ | 🟡 중급 | 오픈 리다이렉트로 OAuth 액세스 토큰 탈취하기 | [Stealing OAuth access tokens via an open redirect](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect) |
| ⬜ | 🔴 고급 | 프록시 페이지로 OAuth 액세스 토큰 탈취하기 | [Stealing OAuth access tokens via a proxy page](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page) |

<a id="file-upload"></a>
## 파일 업로드 취약점

원문 주제: File upload vulnerabilities · 노트: [notes/22-file-upload](notes/22-file-upload/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 웹 셸 업로드를 통한 원격 코드 실행 | [Remote code execution via web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload) |
| ⬜ | 🟢 초급 | Content-Type 제한을 우회한 웹 셸 업로드 | [Web shell upload via Content-Type restriction bypass](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass) |
| ⬜ | 🟡 중급 | 경로 순회를 이용한 웹 셸 업로드 | [Web shell upload via path traversal](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-path-traversal) |
| ⬜ | 🟡 중급 | 확장자 블랙리스트를 우회한 웹 셸 업로드 | [Web shell upload via extension blacklist bypass](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass) |
| ⬜ | 🟡 중급 | 난독화한 파일 확장자를 이용한 웹 셸 업로드 | [Web shell upload via obfuscated file extension](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-obfuscated-file-extension) |
| ⬜ | 🟡 중급 | 폴리글랏 웹 셸 업로드를 통한 원격 코드 실행 | [Remote code execution via polyglot web shell upload](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-polyglot-web-shell-upload) |
| ⬜ | 🔴 고급 | 경쟁 상태를 이용한 웹 셸 업로드 | [Web shell upload via race condition](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition) |

<a id="jwt"></a>
## JWT 공격

원문 주제: JWT · 노트: [notes/23-jwt](notes/23-jwt/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 서명을 검증하지 않는 JWT 인증 우회 | [JWT authentication bypass via unverified signature](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature) |
| ⬜ | 🟢 초급 | 결함 있는 서명 검증을 이용한 JWT 인증 우회 | [JWT authentication bypass via flawed signature verification](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification) |
| ⬜ | 🟡 중급 | 약한 서명 키를 이용한 JWT 인증 우회 | [JWT authentication bypass via weak signing key](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-weak-signing-key) |
| ⬜ | 🟡 중급 | jwk 헤더 인젝션을 이용한 JWT 인증 우회 | [JWT authentication bypass via jwk header injection](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jwk-header-injection) |
| ⬜ | 🟡 중급 | jku 헤더 인젝션을 이용한 JWT 인증 우회 | [JWT authentication bypass via jku header injection](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection) |
| ⬜ | 🟡 중급 | kid 헤더 경로 순회를 이용한 JWT 인증 우회 | [JWT authentication bypass via kid header path traversal](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal) |
| ⬜ | 🔴 고급 | 알고리즘 혼동을 이용한 JWT 인증 우회 | [JWT authentication bypass via algorithm confusion](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion) |
| ⬜ | 🔴 고급 | 노출된 키 없이 알고리즘 혼동을 이용한 JWT 인증 우회 | [JWT authentication bypass via algorithm confusion with no exposed key](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key) |

<a id="essential-skills"></a>
## 필수 스킬

원문 주제: Essential skills · 노트: [notes/24-essential-skills](notes/24-essential-skills/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | 표적 스캔으로 취약점 빠르게 찾기 | [Discovering vulnerabilities quickly with targeted scanning](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning) |
| ⬜ | 🟡 중급 | 비표준 데이터 구조 스캔하기 | [Scanning non-standard data structures](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-scanning-non-standard-data-structures) |

<a id="prototype-pollution"></a>
## 프로토타입 오염

원문 주제: Prototype pollution · 노트: [notes/25-prototype-pollution](notes/25-prototype-pollution/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | 브라우저 API를 통한 클라이언트 측 프로토타입 오염 | [Client-side prototype pollution via browser APIs](https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis/lab-prototype-pollution-client-side-prototype-pollution-via-browser-apis) |
| ⬜ | 🟡 중급 | 클라이언트 측 프로토타입 오염을 통한 DOM XSS | [DOM XSS via client-side prototype pollution](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-client-side-prototype-pollution) |
| ⬜ | 🟡 중급 | 다른 프로토타입 오염 경로를 통한 DOM XSS | [DOM XSS via an alternative prototype pollution vector](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-an-alternative-prototype-pollution-vector) |
| ⬜ | 🟡 중급 | 허술한 입력 정제를 통한 클라이언트 측 프로토타입 오염 | [Client-side prototype pollution via flawed sanitization](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-via-flawed-sanitization) |
| ⬜ | 🟡 중급 | 서드파티 라이브러리의 클라이언트 측 프로토타입 오염 | [Client-side prototype pollution in third-party libraries](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries) |
| ⬜ | 🟡 중급 | 서버 측 프로토타입 오염을 통한 권한 상승 | [Privilege escalation via server-side prototype pollution](https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution) |
| ⬜ | 🟡 중급 | 오염된 속성이 반사되지 않을 때 서버 측 프로토타입 오염 탐지하기 | [Detecting server-side prototype pollution without polluted property reflection](https://portswigger.net/web-security/prototype-pollution/server-side/lab-detecting-server-side-prototype-pollution-without-polluted-property-reflection) |
| ⬜ | 🟡 중급 | 허술한 입력 필터를 우회하는 서버 측 프로토타입 오염 | [Bypassing flawed input filters for server-side prototype pollution](https://portswigger.net/web-security/prototype-pollution/server-side/lab-bypassing-flawed-input-filters-for-server-side-prototype-pollution) |
| ⬜ | 🟡 중급 | 서버 측 프로토타입 오염을 통한 원격 코드 실행 | [Remote code execution via server-side prototype pollution](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution) |
| ⬜ | 🔴 고급 | 서버 측 프로토타입 오염으로 민감한 데이터 유출하기 | [Exfiltrating sensitive data via server-side prototype pollution](https://portswigger.net/web-security/prototype-pollution/server-side/lab-exfiltrating-sensitive-data-via-server-side-prototype-pollution) |

<a id="graphql"></a>
## GraphQL API 취약점

원문 주제: GraphQL API vulnerabilities · 노트: [notes/26-graphql](notes/26-graphql/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 비공개 GraphQL 게시물에 접근하기 | [Accessing private GraphQL posts](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts) |
| ⬜ | 🟡 중급 | 비공개 GraphQL 필드가 실수로 노출됨 | [Accidental exposure of private GraphQL fields](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure) |
| ⬜ | 🟡 중급 | 숨겨진 GraphQL 엔드포인트 찾기 | [Finding a hidden GraphQL endpoint](https://portswigger.net/web-security/graphql/lab-graphql-find-the-endpoint) |
| ⬜ | 🟡 중급 | GraphQL 무차별 대입 방어 우회하기 | [Bypassing GraphQL brute force protections](https://portswigger.net/web-security/graphql/lab-graphql-brute-force-protection-bypass) |
| ⬜ | 🟡 중급 | GraphQL로 CSRF 공격하기 | [Performing CSRF exploits over GraphQL](https://portswigger.net/web-security/graphql/lab-graphql-csrf-via-graphql-api) |

<a id="race-conditions"></a>
## 경쟁 상태 (Race condition)

원문 주제: Race conditions · 노트: [notes/27-race-conditions](notes/27-race-conditions/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 한도 초과(limit overrun) 경쟁 상태 | [Limit overrun race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun) |
| ⬜ | 🟡 중급 | 경쟁 상태로 요청 횟수 제한 우회하기 | [Bypassing rate limits via race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-bypassing-rate-limits) |
| ⬜ | 🟡 중급 | 여러 엔드포인트에 걸친 경쟁 상태 | [Multi-endpoint race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-multi-endpoint) |
| ⬜ | 🟡 중급 | 단일 엔드포인트 경쟁 상태 | [Single-endpoint race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-single-endpoint) |
| ⬜ | 🟡 중급 | 시간에 민감한 취약점 공격하기 | [Exploiting time-sensitive vulnerabilities](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities) |
| ⬜ | 🔴 고급 | 부분 생성(partial construction) 경쟁 상태 | [Partial construction race conditions](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction) |

<a id="nosql-injection"></a>
## NoSQL 인젝션

원문 주제: NoSQL injection · 노트: [notes/28-nosql-injection](notes/28-nosql-injection/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | NoSQL 인젝션 탐지하기 | [Detecting NoSQL injection](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection) |
| ⬜ | 🟢 초급 | NoSQL 연산자 인젝션으로 인증 우회하기 | [Exploiting NoSQL operator injection to bypass authentication](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication) |
| ⬜ | 🟡 중급 | NoSQL 인젝션으로 데이터 빼내기 | [Exploiting NoSQL injection to extract data](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-data) |
| ⬜ | 🟡 중급 | NoSQL 연산자 인젝션으로 알 수 없는 필드 빼내기 | [Exploiting NoSQL operator injection to extract unknown fields](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-unknown-fields) |

<a id="api-testing"></a>
## API 테스트

원문 주제: API testing · 노트: [notes/29-api-testing](notes/29-api-testing/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 문서를 이용해 API 엔드포인트 공격하기 | [Exploiting an API endpoint using documentation](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation) |
| ⬜ | 🟡 중급 | 쿼리 문자열의 서버 측 파라미터 오염 공격하기 | [Exploiting server-side parameter pollution in a query string](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string) |
| ⬜ | 🟡 중급 | 사용하지 않는 API 엔드포인트 찾아서 공격하기 | [Finding and exploiting an unused API endpoint](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint) |
| ⬜ | 🟡 중급 | 대량 할당(mass assignment) 취약점 공격하기 | [Exploiting a mass assignment vulnerability](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability) |
| ⬜ | 🔴 고급 | REST URL의 서버 측 파라미터 오염 공격하기 | [Exploiting server-side parameter pollution in a REST URL](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url) |

<a id="llm-attacks"></a>
## 웹 LLM 공격

원문 주제: Web LLM attacks · 노트: [notes/30-llm-attacks](notes/30-llm-attacks/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 권한이 과도한 LLM API 공격하기 | [Exploiting LLM APIs with excessive agency](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency) |
| ⬜ | 🟡 중급 | LLM API의 취약점 공격하기 | [Exploiting vulnerabilities in LLM APIs](https://portswigger.net/web-security/llm-attacks/lab-exploiting-vulnerabilities-in-llm-apis) |
| ⬜ | 🟡 중급 | 간접 프롬프트 인젝션 | [Indirect prompt injection](https://portswigger.net/web-security/llm-attacks/lab-indirect-prompt-injection) |
| ⬜ | 🔴 고급 | LLM의 안전하지 않은 출력 처리 공격하기 | [Exploiting insecure output handling in LLMs](https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms) |
| ⬜ | 🟢 초급 | AI 에이전트로 파괴적인 작업 수행시키기 | [Exploiting AI agents to perform destructive actions](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-indirect-prompt-injection-via-ai-powered-scan) |
| ⬜ | 🟢 초급 | AI 에이전트로 민감한 정보 유출하기 | [Exploiting AI agents to exfiltrate sensitive information](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-sensitive-information-exfiltration) |
| ⬜ | 🟡 중급 | AI 에이전트로 2차 취약점 유발하기 | [Exploiting AI agents to trigger secondary vulnerabilities](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-exploiting-target-website-vulnerabilities-to-bypass-restrictions) |
| ⬜ | 🟡 중급 | AI 스캐너 방어를 우회해 민감한 정보 유출하기 | [Bypassing AI scanner defenses to exfiltrate sensitive information](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information) |

<a id="web-cache-deception"></a>
## 웹 캐시 디셉션

원문 주제: Web cache deception · 노트: [notes/31-web-cache-deception](notes/31-web-cache-deception/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | 경로 매핑을 이용한 웹 캐시 디셉션 | [Exploiting path mapping for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-mapping) |
| ⬜ | 🟡 중급 | 경로 구분자를 이용한 웹 캐시 디셉션 | [Exploiting path delimiters for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters) |
| ⬜ | 🟡 중급 | 오리진 서버 정규화를 이용한 웹 캐시 디셉션 | [Exploiting origin server normalization for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-origin-server-normalization) |
| ⬜ | 🟡 중급 | 캐시 서버 정규화를 이용한 웹 캐시 디셉션 | [Exploiting cache server normalization for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-cache-server-normalization) |
| ⬜ | 🔴 고급 | 정확히 일치하는 캐시 규칙을 이용한 웹 캐시 디셉션 | [Exploiting exact-match cache rules for web cache deception](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-exact-match-cache-rules) |

<a id="mcp-server"></a>
## MCP 서버 취약점

원문 주제: MCP server vulnerabilities · 노트: [notes/32-mcp-server](notes/32-mcp-server/README.md)

| 상태 | 난이도 | 랩 (한글) | 원문 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | MCP 서버 도구의 SQL 인젝션 | [SQL injection in an MCP server tool](https://portswigger.net/web-security/mcp/lab-sql-injection-in-an-mcp-tool) |
| ⬜ | 🟢 초급 | MCP 서버 도구의 접근 통제 결함 | [Broken access control in an MCP server tool](https://portswigger.net/web-security/mcp/lab-broken-access-control-in-an-mcp-tool) |
| ⬜ | 🟢 초급 | 도구를 숨기기만 하고 제한하지 않는 MCP 서버 | [MCP server hides tools without restricting them](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them) |
| ⬜ | 🟡 중급 | 인증 실패 시 열린 채로 동작하는(fail-open) MCP 서버 | [MCP server authentication fails open](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open) |
| ⬜ | 🟡 중급 | 인증에 MCP 세션 ID를 쓰는 경우 | [MCP session ID used for authentication](https://portswigger.net/web-security/mcp/lab-mcp-session-id-used-for-authentication) |
| ⬜ | 🔴 고급 | 동적 클라이언트 등록을 통한 MCP OAuth 계정 탈취 | [MCP OAuth account takeover via dynamic client registration](https://portswigger.net/web-security/mcp/lab-mcp-oauth-account-takeover-via-dynamic-client-registration) |
