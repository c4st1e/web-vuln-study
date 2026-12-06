# 크로스 사이트 스크립팅 (XSS)

- 원문 주제: Cross-site scripting
- 공식 랩 목록: [LABS.md](../../LABS.md#xss)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.

## 핵심 개념

- 

## 공격 흐름 / 체크리스트

1. 

## 자주 쓰는 페이로드

```text

```

## 방어 방법

- 

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [아무것도 인코딩되지 않은 HTML 컨텍스트의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded) | |
| ⬜ | 🟢 초급 | [아무것도 인코딩되지 않은 HTML 컨텍스트의 Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded) | |
| ⬜ | 🟢 초급 | [source가 location.search이고 sink가 document.write인 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink) | |
| ⬜ | 🟢 초급 | [source가 location.search이고 sink가 innerHTML인 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink) | |
| ⬜ | 🟢 초급 | [location.search source와 jQuery 앵커 href 속성 sink의 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink) | |
| ⬜ | 🟢 초급 | [hashchange 이벤트와 jQuery 셀렉터 sink의 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event) | |
| ⬜ | 🟢 초급 | [꺾쇠괄호가 HTML 인코딩된 속성 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded) | |
| ⬜ | 🟢 초급 | [큰따옴표가 HTML 인코딩된 앵커 href 속성 안의 Stored XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded) | |
| ⬜ | 🟢 초급 | [꺾쇠괄호가 HTML 인코딩된 JavaScript 문자열 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded) | |
| ⬜ | 🟡 중급 | [select 요소 안에서 location.search source와 document.write sink를 쓰는 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element) | |
| ⬜ | 🟡 중급 | [꺾쇠괄호와 큰따옴표가 HTML 인코딩된 AngularJS 표현식의 DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression) | |
| ⬜ | 🟡 중급 | [Reflected DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected) | |
| ⬜ | 🟡 중급 | [Stored DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored) | |
| ⬜ | 🟡 중급 | [대부분의 태그와 속성이 차단된 HTML 컨텍스트의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked) | |
| ⬜ | 🟡 중급 | [커스텀 태그 외 모든 태그가 차단된 HTML 컨텍스트의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked) | |
| ⬜ | 🟡 중급 | [일부 SVG 마크업이 허용된 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed) | |
| ⬜ | 🟡 중급 | [canonical link 태그 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag) | |
| ⬜ | 🟡 중급 | [작은따옴표와 백슬래시가 이스케이프된 JavaScript 문자열 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped) | |
| ⬜ | 🟡 중급 | [꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표는 이스케이프된 JavaScript 문자열 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped) | |
| ⬜ | 🟡 중급 | [꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표·백슬래시는 이스케이프된 onclick 이벤트 안의 Stored XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped) | |
| ⬜ | 🟡 중급 | [꺾쇠괄호·따옴표·백슬래시·백틱이 유니코드 이스케이프된 템플릿 리터럴 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped) | |
| ⬜ | 🟡 중급 | [XSS로 쿠키 탈취하기](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-stealing-cookies) | |
| ⬜ | 🟡 중급 | [XSS로 비밀번호 가로채기](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords) | |
| ⬜ | 🟡 중급 | [XSS로 CSRF 방어 우회하기](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-perform-csrf) | |
| ⬜ | 🔴 고급 | [문자열 없이 AngularJS 샌드박스를 탈출하는 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings) | |
| ⬜ | 🔴 고급 | [AngularJS 샌드박스 탈출과 CSP가 있는 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp) | |
| ⬜ | 🔴 고급 | [이벤트 핸들러와 href 속성이 차단된 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked) | |
| ⬜ | 🔴 고급 | [일부 문자가 차단된 JavaScript URL 안의 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked) | |
| ⬜ | 🟡 중급 | [매우 엄격한 CSP로 보호된 Reflected XSS: dangling markup 공격](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack) | |
| ⬜ | 🔴 고급 | [CSP로 보호된 Reflected XSS: CSP 우회](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass) | |

## 참고

- 
