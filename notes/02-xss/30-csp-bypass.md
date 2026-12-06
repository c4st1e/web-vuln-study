# CSP로 보호된 Reflected XSS: CSP 우회

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

CSP가 걸려 있지만 CSP 설정을 우회할 여지가 있다.

## 풀이

검색 기능에 반사 XSS가 있지만 CSP가 스크립트 실행을 막는다. 응답의 `Content-Security-Policy` 헤더를 보면 `report-uri` 디렉티브가 `token` 쿼리 파라미터 값을 그대로 정책 문자열에 넣는다. 이 `token`을 통해 내가 원하는 CSP 디렉티브를 정책에 끼워 넣을 수 있다.

`script-src-elem` 디렉티브로 기존 `script-src` 규칙을 덮어쓰고 `'unsafe-inline'`을 허용시키면 인라인 스크립트가 실행된다.

```
/?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

URL 인코딩하면:

```
/?search=%3Cscript%3Ealert%281%29%3C%2Fscript%3E&token=;script-src-elem%20%27unsafe-inline%27
```

## 포인트

- 사용자 입력이 CSP 정책 문자열 자체에 반영되면 공격자가 디렉티브를 주입해 CSP를 스스로 무력화할 수 있다.
- `script-src-elem`은 script 요소에만 적용되며 기존 `script-src`를 덮어써서 `'unsafe-inline'`을 되살린다.
