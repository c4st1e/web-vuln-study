# HTTP Host 헤더 공격

- 원문 주제: HTTP Host header attacks
- 공식 랩 목록: [LABS.md](../../LABS.md#host-header)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

애플리케이션이 `Host`(또는 `X-Forwarded-Host`) 헤더를 **신뢰하고 로직에 사용**할 때 생기는 취약점. 공격자가 이 값을 조작해 비밀번호 재설정 링크를 자기 도메인으로 보내거나(포이즈닝), 가상 호스트 라우팅을 악용해 내부로 접근(routing-based SSRF)한다.

## 공격 흐름 / 체크리스트

1. `Host` 값을 임의로 바꿔도 응답이 정상인지(연결 상태 공격, 중복 Host 등) 본다.
2. 비밀번호 재설정 등에서 **링크·메일 내용에 Host가 반영**되는지 확인(포이즈닝).
3. `X-Forwarded-Host`가 Host를 덮어쓰는지 시험한다.
4. Host 검증을 우회해 내부 호스트로 라우팅되는지(routing-based SSRF) 본다.
5. 캐시와 결합되면 Host 반영으로 캐시 오염도 가능.

## 자주 쓰는 페이로드

```text
# 재설정 포이즈닝
POST /forgot-password
Host: attacker.com
→ 메일의 재설정 링크가 attacker.com 으로 생성

# X-Forwarded-Host 덮어쓰기
Host: VICTIM
X-Forwarded-Host: attacker.com

# 라우팅 기반 SSRF
Host: 192.168.0.1

# 중복/모호한 Host (검증 우회)
Host: VICTIM
Host: attacker.com
```

## 방어 방법

- URL·링크 생성에 요청 `Host`를 쓰지 말고, **서버에 설정된 도메인**을 쓴다.
- `X-Forwarded-Host` 등 신뢰하지 않는 헤더를 로직에 쓰지 않는다.
- 허용된 Host 값만 받고, 일치하지 않으면 거부한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [기본 비밀번호 재설정 포이즈닝](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-basic-password-reset-poisoning) |[풀이](01-host-header-basic-password-reset-poisoning.md) |
| ⬜ | 🟢 초급 | [Host 헤더를 이용한 인증 우회](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass) |[풀이](02-host-header-authentication-bypass.md) |
| ⬜ | 🟡 중급 | [모호한 요청을 이용한 웹 캐시 포이즈닝](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-web-cache-poisoning-via-ambiguous-requests) |[풀이](03-host-header-web-cache-poisoning-via-ambiguous-requests.md) |
| ⬜ | 🟡 중급 | [라우팅 기반 SSRF](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf) |[풀이](04-host-header-routing-based-ssrf.md) |
| ⬜ | 🟡 중급 | [결함 있는 요청 파싱을 이용한 SSRF](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing) |[풀이](05-host-header-ssrf-via-flawed-request-parsing.md) |
| ⬜ | 🟡 중급 | [연결 상태 공격으로 Host 검증 우회하기](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack) |[풀이](06-host-header-host-validation-bypass-via-connection-state-atta.md) |
| ⬜ | 🔴 고급 | [dangling markup을 이용한 비밀번호 재설정 포이즈닝](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-password-reset-poisoning-via-dangling-markup) |[풀이](07-host-header-password-reset-poisoning-via-dangling-markup.md) |

## 참고

- [PortSwigger — HTTP Host header attacks](https://portswigger.net/web-security/host-header)
