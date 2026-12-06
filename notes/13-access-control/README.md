# 접근 통제 취약점

- 원문 주제: Access control vulnerabilities
- 공식 랩 목록: [LABS.md](../../LABS.md#access-control)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

인증(누구인가)과 달리, **인가(무엇을 할 수 있는가)**가 제대로 적용되지 않아 권한 밖 기능·데이터에 접근하는 취약점.

- **수직적(vertical)**: 일반 사용자가 관리자 기능에 접근
- **수평적(horizontal)**: 내 권한 수준이지만 **남의 자원**에 접근(IDOR)
- **컨텍스트 의존**: 다단계 과정의 순서·상태를 건너뛰어 통제 우회

## 공격 흐름 / 체크리스트

1. 권한이 필요한 기능·자원을 식별한다(관리자 페이지, 다른 사용자 데이터).
2. 낮은 권한/다른 사용자로 **직접 접근**을 시도한다.
   - 관리자 URL을 추측/노출된 경로로 직접 요청
   - `id`, `user` 파라미터를 남의 값으로 변경(IDOR)
   - 권한을 요청 파라미터/프로필/쿠키로 바꿀 수 있는지
3. URL 기반 통제면 메서드 변경, 대소문자, 경로 트릭으로 우회.
4. 다단계 과정이면 중간 단계를 건너뛰어 본다.
5. `Referer` 헤더에만 의존하면 위조한다.

## 자주 쓰는 페이로드

```text
# 관리자 기능 직접 접근
GET /admin
GET /admin-a1b2c3   (노출된 예측 불가 경로)

# IDOR - 남의 자원
GET /account?id=carlos
GET /download?file=/users/carlos/invoice.pdf

# 권한 파라미터 조작
POST /account  ...  roleid=2
{"roles":["admin"]}   (프로필 업데이트에 추가)

# URL 통제 우회
X-Original-URL: /admin
GET /ADMIN  /admin/  (대소문자·슬래시)
```

## 방어 방법

- 기본값을 **거부(deny by default)**로 두고, 모든 요청에서 서버 측 인가 검사를 한다.
- 클라이언트가 보낸 역할·ID를 신뢰하지 않고 세션에서 확인한다.
- 자원 접근 시 **소유자/권한을 매번 검증**한다(IDOR 방지).
- 통제를 URL·메서드·Referer가 아니라 세션과 자원 단위로 건다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [보호되지 않은 관리자 기능](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) |[풀이](01-unprotected-admin-functionality.md) |
| ⬜ | 🟢 초급 | [예측하기 어려운 URL에 있는 보호되지 않은 관리자 기능](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) |[풀이](02-unprotected-admin-functionality-with-unpredictable-url.md) |
| ⬜ | 🟢 초급 | [요청 파라미터로 제어되는 사용자 권한(role)](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter) |[풀이](03-user-role-controlled-by-request-parameter.md) |
| ⬜ | 🟢 초급 | [사용자 프로필에서 수정할 수 있는 사용자 권한(role)](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile) |[풀이](04-user-role-can-be-modified-in-user-profile.md) |
| ⬜ | 🟢 초급 | [요청 파라미터로 제어되는 사용자 ID](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter) |[풀이](05-user-id-controlled-by-request-parameter.md) |
| ⬜ | 🟢 초급 | [요청 파라미터로 제어되는 사용자 ID (예측 불가능한 ID)](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) |[풀이](06-user-id-controlled-by-request-parameter-with-unpredictable-u.md) |
| ⬜ | 🟢 초급 | [요청 파라미터로 제어되는 사용자 ID: 리다이렉트로 데이터 유출](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) |[풀이](07-user-id-controlled-by-request-parameter-with-data-leakage-in.md) |
| ⬜ | 🟢 초급 | [요청 파라미터로 제어되는 사용자 ID: 비밀번호 노출](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) |[풀이](08-user-id-controlled-by-request-parameter-with-password-disclo.md) |
| ⬜ | 🟢 초급 | [안전하지 않은 직접 객체 참조(IDOR)](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references) |[풀이](09-insecure-direct-object-references.md) |
| ⬜ | 🟡 중급 | [우회할 수 있는 URL 기반 접근 통제](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented) |[풀이](10-url-based-access-control-can-be-circumvented.md) |
| ⬜ | 🟡 중급 | [우회할 수 있는 메서드 기반 접근 통제](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented) |[풀이](11-method-based-access-control-can-be-circumvented.md) |
| ⬜ | 🟡 중급 | [한 단계에만 접근 통제가 없는 다단계 프로세스](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step) |[풀이](12-multi-step-process-with-no-access-control-on-one-step.md) |
| ⬜ | 🟡 중급 | [Referer 기반 접근 통제](https://portswigger.net/web-security/access-control/lab-referer-based-access-control) |[풀이](13-referer-based-access-control.md) |

## 참고

- [PortSwigger — Access control](https://portswigger.net/web-security/access-control)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
