# 인증 취약점

- 원문 주제: Authentication
- 공식 랩 목록: [LABS.md](../../LABS.md#authentication)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

로그인·2FA·비밀번호 재설정 등 **신원 확인 절차의 결함**을 노린다. 흔한 결함:

- 사용자명 열거(응답 문구/시간/계정 잠금 차이로 존재 여부 노출)
- 허술한 무차별 대입 방어(IP만 차단, 요청당 다중 자격 증명)
- 2FA 로직 결함(검증 단계 건너뛰기, 무차별 대입)
- 비밀번호 재설정 결함(토큰 예측, Host 헤더 포이즈닝)
- "로그인 유지" 쿠키의 약한 설계

## 공격 흐름 / 체크리스트

1. 로그인 응답이 사용자명 유무에 따라 다른지 본다(문구, 길이, 시간).
2. 유효 사용자명을 찾은 뒤 비밀번호를 무차별 대입한다.
3. 대입 방어를 살핀다: IP 차단은 X-Forwarded-For로 우회, 계정 잠금 중에도 응답 차이가 새는지.
4. 2FA 단계를 건너뛰거나(해당 URL 직접 접근) 코드를 무차별 대입할 수 있는지.
5. 비밀번호 재설정 흐름의 토큰·Host 헤더·중간 로직을 점검한다.

## 자주 쓰는 페이로드

```text
# 사용자명 열거 (Intruder로 응답 차이 관찰)
username=§list§ & password=wrong

# IP 차단 우회
X-Forwarded-For: 1.2.3.4   (요청마다 변경)

# 로그인 유지 쿠키 (예: base64(user:md5(pw)))  → 오프라인으로 추측
stay-logged-in: d2llbmVyOjUxZGMz...

# 비밀번호 재설정 포이즈닝 (재설정 링크를 공격자 호스트로)
Host: attacker.com
X-Forwarded-Host: attacker.com
```

## 방어 방법

- 로그인·재설정·열거 응답을 **구분 불가능하게** 통일한다(문구·시간·동작).
- 무차별 대입에 레이트리밋·CAPTCHA·계정 보호를 두되, IP에만 의존하지 않는다.
- 2FA는 서버가 모든 단계의 상태를 강제하고, 코드 시도를 제한한다.
- 재설정 토큰은 예측 불가·단기·일회용. 링크 생성에 Host 헤더를 쓰지 않는다.
- 비밀번호는 강력한 해시(bcrypt/argon2)로 저장한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [응답 차이로 사용자명 알아내기](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) |[풀이](01-username-enumeration-via-different-responses.md) |
| ⬜ | 🟢 초급 | [간단한 2FA 우회](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) |[풀이](02-2fa-simple-bypass.md) |
| ⬜ | 🟢 초급 | [비밀번호 재설정 로직 결함](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic) |[풀이](03-password-reset-broken-logic.md) |
| ⬜ | 🟡 중급 | [미묘한 응답 차이로 사용자명 알아내기](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses) |[풀이](04-username-enumeration-via-subtly-different-responses.md) |
| ⬜ | 🟡 중급 | [응답 시간으로 사용자명 알아내기](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing) |[풀이](05-username-enumeration-via-response-timing.md) |
| ⬜ | 🟡 중급 | [허술한 무차별 대입 방어: IP 차단](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block) |[풀이](06-broken-bruteforce-protection-ip-block.md) |
| ⬜ | 🟡 중급 | [계정 잠금으로 사용자명 알아내기](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock) |[풀이](07-username-enumeration-via-account-lock.md) |
| ⬜ | 🟡 중급 | [2FA 로직 결함](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic) |[풀이](08-2fa-broken-logic.md) |
| ⬜ | 🟡 중급 | [로그인 유지(stay-logged-in) 쿠키 무차별 대입하기](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie) |[풀이](09-brute-forcing-a-stay-logged-in-cookie.md) |
| ⬜ | 🟡 중급 | [오프라인 비밀번호 크래킹](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking) |[풀이](10-offline-password-cracking.md) |
| ⬜ | 🟡 중급 | [미들웨어를 통한 비밀번호 재설정 포이즈닝](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware) |[풀이](11-password-reset-poisoning-via-middleware.md) |
| ⬜ | 🟡 중급 | [비밀번호 변경 기능으로 비밀번호 무차별 대입하기](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change) |[풀이](12-password-brute-force-via-password-change.md) |
| ⬜ | 🔴 고급 | [허술한 무차별 대입 방어: 요청 하나에 여러 자격 증명](https://portswigger.net/web-security/authentication/password-based/lab-broken-brute-force-protection-multiple-credentials-per-request) |[풀이](13-broken-brute-force-protection-multiple-credentials-per-reque.md) |
| ⬜ | 🔴 고급 | [무차별 대입으로 2FA 우회하기](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack) |[풀이](14-2fa-bypass-using-a-brute-force-attack.md) |

## 참고

- [PortSwigger — Authentication](https://portswigger.net/web-security/authentication)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
