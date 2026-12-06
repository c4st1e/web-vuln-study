# HTTP 요청 스머글링

- 원문 주제: HTTP request smuggling
- 공식 랩 목록: [LABS.md](../../LABS.md#request-smuggling)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

프론트엔드(프록시/CDN)와 백엔드가 **요청의 경계를 다르게 해석**할 때, 공격자가 한 요청 안에 숨긴 요청을 백엔드가 별도 요청으로 처리하게 만드는 공격. 다음 사용자의 요청 앞에 공격자 데이터가 붙어 세션 탈취·캐시 오염·접근 통제 우회로 이어진다.

고전적 원인은 `Content-Length`(CL)와 `Transfer-Encoding`(TE)을 둘이 다르게 다루는 것.

| 유형 | 프론트엔드 기준 | 백엔드 기준 |
|---|---|---|
| **CL.TE** | Content-Length | Transfer-Encoding |
| **TE.CL** | Transfer-Encoding | Content-Length |
| **TE.TE** | 둘 다 TE 지원하나 한쪽이 난독화로 무시 | |

HTTP/2 환경에서는 다운그레이드 과정에서 CRLF 주입, H2.CL/H2.TE 등 변종이 생긴다.

## 공격 흐름 / 체크리스트

1. CL.TE / TE.CL를 **타이밍**이나 **차등 응답**으로 탐지한다.
2. 어느 유형인지 확정한다.
3. 숨긴 요청(prefix)을 넣어 다음 요청에 영향을 준다.
4. 목적에 맞게 악용한다: 프론트 보안 통제 우회, 다른 사용자 요청 가로채기, 반사 XSS 전달, 캐시 오염.
5. HTTP/2면 CRLF 주입, 다운그레이드 변종을 시험한다.

## 자주 쓰는 페이로드

```text
# CL.TE (프론트는 CL로 전체를 하나로, 백엔드는 TE로 0에서 끊음 → G가 다음 요청에 붙음)
POST / HTTP/1.1
Host: VICTIM
Content-Length: 6
Transfer-Encoding: chunked

0

G

# TE 헤더 난독화 (TE.TE)
Transfer-Encoding: xchunked
Transfer-Encoding:[tab]chunked
Transfer-Encoding
 : chunked
```

> 실습은 반드시 Burp Repeater에서 "Content-Length 자동 갱신 끄기", HTTP/1로 보내기 등 세팅이 필요하다. Burp의 HTTP Request Smuggler 확장이 탐지를 돕는다.

## 방어 방법

- 프론트엔드와 백엔드가 **같은 HTTP 구현/해석**을 쓰게 한다.
- 백엔드 연결을 요청마다 재사용하지 않거나, HTTP/2를 끝단까지 유지해 다운그레이드를 없앤다.
- 모호한 요청(CL과 TE 동시 존재 등)은 거부한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 응답 차이로 CL.TE 취약점 확인하기](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-cl-te-via-differential-responses) |[풀이](01-confirming-cl-te-via-differential-responses.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 응답 차이로 TE.CL 취약점 확인하기](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses) |[풀이](02-confirming-te-cl-via-differential-responses.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (CL.TE)](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te) |[풀이](03-bypass-front-end-controls-cl-te.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (TE.CL)](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-te-cl) |[풀이](04-bypass-front-end-controls-te-cl.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드의 요청 재작성 내용 알아내기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-reveal-front-end-request-rewriting) |[풀이](05-reveal-front-end-request-rewriting.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 다른 사용자의 요청 가로채기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-capture-other-users-requests) |[풀이](06-capture-other-users-requests.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 Reflected XSS 전달하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss) |[풀이](07-deliver-reflected-xss.md) |
| ⬜ | 🟡 중급 | [H2.TE 요청 스머글링을 통한 응답 큐 오염](https://portswigger.net/web-security/request-smuggling/advanced/response-queue-poisoning/lab-request-smuggling-h2-response-queue-poisoning-via-te-request-smuggling) |[풀이](08-request-smuggling-h2-response-queue-poisoning-via-te-request.md) |
| ⬜ | 🟡 중급 | [H2.CL 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-cl-request-smuggling) |[풀이](09-request-smuggling-h2-cl-request-smuggling.md) |
| ⬜ | 🟡 중급 | [CRLF 인젝션을 통한 HTTP/2 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-smuggling-via-crlf-injection) |[풀이](10-request-smuggling-h2-request-smuggling-via-crlf-injection.md) |
| ⬜ | 🟡 중급 | [CRLF 인젝션을 통한 HTTP/2 요청 분할](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-splitting-via-crlf-injection) |[풀이](11-request-smuggling-h2-request-splitting-via-crlf-injection.md) |
| ⬜ | 🔴 고급 | [0.CL 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-0cl-request-smuggling) |[풀이](12-request-smuggling-0cl-request-smuggling.md) |
| ⬜ | 🟡 중급 | [CL.0 요청 스머글링](https://portswigger.net/web-security/request-smuggling/browser/cl-0/lab-cl-0-request-smuggling) |[풀이](13-cl-0-request-smuggling.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 기본 CL.TE 취약점](https://portswigger.net/web-security/request-smuggling/lab-basic-cl-te) |[풀이](14-basic-cl-te.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 기본 TE.CL 취약점](https://portswigger.net/web-security/request-smuggling/lab-basic-te-cl) |[풀이](15-basic-te-cl.md) |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: TE 헤더 난독화하기](https://portswigger.net/web-security/request-smuggling/lab-obfuscating-te-header) |[풀이](16-obfuscating-te-header.md) |
| ⬜ | 🔴 고급 | [HTTP 요청 스머글링으로 웹 캐시 포이즈닝하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-poisoning) |[풀이](17-perform-web-cache-poisoning.md) |
| ⬜ | 🔴 고급 | [HTTP 요청 스머글링으로 웹 캐시 디셉션하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-deception) |[풀이](18-perform-web-cache-deception.md) |
| ⬜ | 🔴 고급 | [HTTP/2 요청 터널링으로 접근 통제 우회하기](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling) |[풀이](19-request-smuggling-h2-bypass-access-controls-via-request-tunn.md) |
| ⬜ | 🔴 고급 | [HTTP/2 요청 터널링을 통한 웹 캐시 포이즈닝](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-web-cache-poisoning-via-request-tunnelling) |[풀이](20-request-smuggling-h2-web-cache-poisoning-via-request-tunnell.md) |
| ⬜ | 🔴 고급 | [클라이언트 측 디싱크(desync)](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync) |[풀이](21-client-side-desync.md) |
| ⬜ | 🔴 고급 | [서버 측 일시정지(pause) 기반 요청 스머글링](https://portswigger.net/web-security/request-smuggling/browser/pause-based-desync/lab-server-side-pause-based-request-smuggling) |[풀이](22-server-side-pause-based-request-smuggling.md) |

## 참고

- [PortSwigger — HTTP request smuggling](https://portswigger.net/web-security/request-smuggling)
