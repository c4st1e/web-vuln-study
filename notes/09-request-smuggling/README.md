# HTTP 요청 스머글링

- 원문 주제: HTTP request smuggling
- 공식 랩 목록: [LABS.md](../../LABS.md#request-smuggling)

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
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 응답 차이로 CL.TE 취약점 확인하기](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-cl-te-via-differential-responses) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 응답 차이로 TE.CL 취약점 확인하기](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (CL.TE)](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드 보안 통제 우회하기 (TE.CL)](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-te-cl) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 프론트엔드의 요청 재작성 내용 알아내기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-reveal-front-end-request-rewriting) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 다른 사용자의 요청 가로채기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-capture-other-users-requests) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링으로 Reflected XSS 전달하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss) | |
| ⬜ | 🟡 중급 | [H2.TE 요청 스머글링을 통한 응답 큐 오염](https://portswigger.net/web-security/request-smuggling/advanced/response-queue-poisoning/lab-request-smuggling-h2-response-queue-poisoning-via-te-request-smuggling) | |
| ⬜ | 🟡 중급 | [H2.CL 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-cl-request-smuggling) | |
| ⬜ | 🟡 중급 | [CRLF 인젝션을 통한 HTTP/2 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-smuggling-via-crlf-injection) | |
| ⬜ | 🟡 중급 | [CRLF 인젝션을 통한 HTTP/2 요청 분할](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-splitting-via-crlf-injection) | |
| ⬜ | 🔴 고급 | [0.CL 요청 스머글링](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-0cl-request-smuggling) | |
| ⬜ | 🟡 중급 | [CL.0 요청 스머글링](https://portswigger.net/web-security/request-smuggling/browser/cl-0/lab-cl-0-request-smuggling) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 기본 CL.TE 취약점](https://portswigger.net/web-security/request-smuggling/lab-basic-cl-te) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: 기본 TE.CL 취약점](https://portswigger.net/web-security/request-smuggling/lab-basic-te-cl) | |
| ⬜ | 🟡 중급 | [HTTP 요청 스머글링: TE 헤더 난독화하기](https://portswigger.net/web-security/request-smuggling/lab-obfuscating-te-header) | |
| ⬜ | 🔴 고급 | [HTTP 요청 스머글링으로 웹 캐시 포이즈닝하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-poisoning) | |
| ⬜ | 🔴 고급 | [HTTP 요청 스머글링으로 웹 캐시 디셉션하기](https://portswigger.net/web-security/request-smuggling/exploiting/lab-perform-web-cache-deception) | |
| ⬜ | 🔴 고급 | [HTTP/2 요청 터널링으로 접근 통제 우회하기](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling) | |
| ⬜ | 🔴 고급 | [HTTP/2 요청 터널링을 통한 웹 캐시 포이즈닝](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-web-cache-poisoning-via-request-tunnelling) | |
| ⬜ | 🔴 고급 | [클라이언트 측 디싱크(desync)](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync) | |
| ⬜ | 🔴 고급 | [서버 측 일시정지(pause) 기반 요청 스머글링](https://portswigger.net/web-security/request-smuggling/browser/pause-based-desync/lab-server-side-pause-based-request-smuggling) | |

## 참고

- 
