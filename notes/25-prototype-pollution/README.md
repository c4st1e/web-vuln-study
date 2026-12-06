# 프로토타입 오염

- 원문 주제: Prototype pollution
- 공식 랩 목록: [LABS.md](../../LABS.md#prototype-pollution)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

JavaScript에서 객체의 `__proto__`(프로토타입)에 속성을 주입하면, **모든 객체가 그 속성을 상속**한다. 공격자가 `__proto__.x = y` 같은 조작을 하면 애플리케이션 전역 동작을 바꿀 수 있다.

- 클라이언트 측: 오염된 속성이 위험한 sink로 흘러 DOM XSS 등
- 서버 측(Node.js): 오염으로 로직 우회·권한 상승, 때로 RCE

source(URL, JSON 입력)에서 재귀 병합·속성 할당을 거쳐 프로토타입에 도달하는 경로가 핵심.

## 공격 흐름 / 체크리스트

1. 사용자 입력이 객체에 **재귀 병합/할당**되는 곳을 찾는다(쿼리 파싱, JSON merge).
2. `__proto__`/`constructor.prototype` 주입이 전역 객체에 반영되는지 확인한다.
3. 클라이언트면 오염된 속성이 어떤 sink(예: 스크립트 src, 설정 플래그)로 쓰이는지 추적한다.
4. 서버면 오염으로 바뀌는 분기(인가 플래그, 템플릿 옵션)를 찾는다. RCE는 `child_process` 옵션 오염 등.
5. 필터가 `__proto__`를 지우면 `constructor.prototype`, 중첩 키로 우회한다.

## 자주 쓰는 페이로드

```text
# 클라이언트 (URL 쿼리/해시)
?__proto__[gadget]=payload
?constructor[prototype][gadget]=payload

# JSON 입력 (서버 측 병합)
{"__proto__":{"isAdmin":true}}
{"constructor":{"prototype":{"isAdmin":true}}}

# 탐지 (오염 후 아무 객체에서)
({}).gadget   // payload 가 나오면 오염됨

# 서버 측 RCE 벡터 (예시 — child_process 옵션 오염)
{"__proto__":{"shell":"node","argv0":"...","NODE_OPTIONS":"--require=/proc/self/..."}}
```

## 방어 방법

- 재귀 병합/할당 시 `__proto__`, `constructor`, `prototype` 키를 **거부**한다.
- `Object.create(null)`로 프로토타입 없는 객체를 쓰거나, `Map`을 쓴다.
- `Object.freeze(Object.prototype)`로 프로토타입 변경을 막는다.
- 입력 스키마를 검증하는 라이브러리를 쓴다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | [브라우저 API를 통한 클라이언트 측 프로토타입 오염](https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis/lab-prototype-pollution-client-side-prototype-pollution-via-browser-apis) |[풀이](01-prototype-pollution-client-side-prototype-pollution-via-brow.md) |
| ⬜ | 🟡 중급 | [클라이언트 측 프로토타입 오염을 통한 DOM XSS](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-client-side-prototype-pollution) |[풀이](02-prototype-pollution-dom-xss-via-client-side-prototype-pollut.md) |
| ⬜ | 🟡 중급 | [다른 프로토타입 오염 경로를 통한 DOM XSS](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-an-alternative-prototype-pollution-vector) |[풀이](03-prototype-pollution-dom-xss-via-an-alternative-prototype-pol.md) |
| ⬜ | 🟡 중급 | [허술한 입력 정제를 통한 클라이언트 측 프로토타입 오염](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-via-flawed-sanitization) |[풀이](04-prototype-pollution-client-side-prototype-pollution-via-flaw.md) |
| ⬜ | 🟡 중급 | [서드파티 라이브러리의 클라이언트 측 프로토타입 오염](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries) |[풀이](05-prototype-pollution-client-side-prototype-pollution-in-third.md) |
| ⬜ | 🟡 중급 | [서버 측 프로토타입 오염을 통한 권한 상승](https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution) |[풀이](06-privilege-escalation-via-server-side-prototype-pollution.md) |
| ⬜ | 🟡 중급 | [오염된 속성이 반사되지 않을 때 서버 측 프로토타입 오염 탐지하기](https://portswigger.net/web-security/prototype-pollution/server-side/lab-detecting-server-side-prototype-pollution-without-polluted-property-reflection) |[풀이](07-detecting-server-side-prototype-pollution-without-polluted-p.md) |
| ⬜ | 🟡 중급 | [허술한 입력 필터를 우회하는 서버 측 프로토타입 오염](https://portswigger.net/web-security/prototype-pollution/server-side/lab-bypassing-flawed-input-filters-for-server-side-prototype-pollution) |[풀이](08-bypassing-flawed-input-filters-for-server-side-prototype-pol.md) |
| ⬜ | 🟡 중급 | [서버 측 프로토타입 오염을 통한 원격 코드 실행](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution) |[풀이](09-remote-code-execution-via-server-side-prototype-pollution.md) |
| ⬜ | 🔴 고급 | [서버 측 프로토타입 오염으로 민감한 데이터 유출하기](https://portswigger.net/web-security/prototype-pollution/server-side/lab-exfiltrating-sensitive-data-via-server-side-prototype-pollution) |[풀이](10-exfiltrating-sensitive-data-via-server-side-prototype-pollut.md) |

## 참고

- [PortSwigger — Prototype pollution](https://portswigger.net/web-security/prototype-pollution)
