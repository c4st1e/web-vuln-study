# DOM 기반 취약점

- 원문 주제: DOM-based vulnerabilities
- 공식 랩 목록: [LABS.md](../../LABS.md#dom-based)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

서버가 아니라 **클라이언트 JavaScript**가 공격자 제어 데이터를 위험한 함수에 넘겨 생기는 취약점. 데이터가 서버를 거치지 않아 서버 측 방어로는 막히지 않는다.

- **source**: 공격자가 제어하는 입력. `location.search`, `location.hash`, `document.referrer`, `postMessage` 등
- **sink**: 위험하게 동작하는 함수. `innerHTML`, `document.write`, `eval`, `location`, `setTimeout` 등

source에서 sink로 데이터가 **검증 없이 흐르면** 취약하다. XSS뿐 아니라 오픈 리다이렉트, 쿠키 조작 등으로도 이어진다.

## 공격 흐름 / 체크리스트

1. JS에서 source를 읽는 부분을 찾는다(브라우저 DevTools, Burp DOM Invader).
2. 그 값이 어떤 sink로 흘러가는지 데이터 흐름을 추적한다.
3. 중간에 검증/인코딩이 없는지 확인한다.
4. sink 종류에 맞는 페이로드를 만든다.
5. web message(`postMessage`)가 source면, 신뢰 없이 받는지, origin 검사가 있는지 본다.

## 자주 쓰는 페이로드

```text
# innerHTML / document.write sink
<img src=x onerror=alert(1)>

# location.hash를 쓰는 jQuery selector sink
#<img src=x onerror=alert(1)>

# web message sink (공격자 페이지에서)
<iframe src="https://VICTIM" onload="this.contentWindow.postMessage('<img src=x onerror=alert(1)>','*')">

# JavaScript URL sink로 흐를 때
javascript:alert(1)
```

## 방어 방법

- 위험한 sink에 사용자 데이터를 직접 넣지 않는다. `textContent`, `setAttribute` 등 안전한 API를 쓴다.
- `innerHTML`이 꼭 필요하면 새니타이즈한다(DOMPurify).
- `postMessage` 수신 시 **origin을 반드시 검증**하고 데이터를 신뢰하지 않는다.
- `eval`, `setTimeout(문자열)` 등 문자열을 코드로 실행하는 패턴을 피한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | [웹 메시지를 이용한 DOM XSS](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages) |[풀이](01-dom-xss-using-web-messages.md) |
| ⬜ | 🟡 중급 | [웹 메시지와 JavaScript URL을 이용한 DOM XSS](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url) |[풀이](02-dom-xss-using-web-messages-and-a-javascript-url.md) |
| ⬜ | 🟡 중급 | [웹 메시지와 JSON.parse를 이용한 DOM XSS](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse) |[풀이](03-dom-xss-using-web-messages-and-json-parse.md) |
| ⬜ | 🟡 중급 | [DOM 기반 오픈 리다이렉션](https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection) |[풀이](04-dom-open-redirection.md) |
| ⬜ | 🟡 중급 | [DOM 기반 쿠키 조작](https://portswigger.net/web-security/dom-based/cookie-manipulation/lab-dom-cookie-manipulation) |[풀이](05-dom-cookie-manipulation.md) |
| ⬜ | 🔴 고급 | [DOM clobbering으로 XSS 가능하게 만들기](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-xss-exploiting-dom-clobbering) |[풀이](06-dom-xss-exploiting-dom-clobbering.md) |
| ⬜ | 🔴 고급 | [DOM 속성을 clobbering해서 HTML 필터 우회하기](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters) |[풀이](07-dom-clobbering-attributes-to-bypass-html-filters.md) |

## 참고

- [PortSwigger — DOM-based vulnerabilities](https://portswigger.net/web-security/dom-based)
- [PortSwigger — DOM clobbering](https://portswigger.net/web-security/dom-based/dom-clobbering)
