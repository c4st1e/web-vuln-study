# 2FA 로직 결함

- 원문: [Lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

2FA 로직 결함.

## 풀이

`POST /login2`의 `verify` 파라미터가 "어느 사용자의 2FA인지"를 결정하는데, 1차 인증과 묶여 있지 않다.

1. 내 계정으로 2FA 과정을 보며 `verify` 파라미터를 확인하고 로그아웃한다.
2. `GET /login2`를 Repeater로 보내 `verify=carlos`로 바꿔 전송 → carlos용 임시 2FA 코드가 생성된다.
3. 로그인 화면에서 **내** 사용자명/비밀번호를 넣고 아무 2FA 코드나 제출한다.
4. `POST /login2`를 Intruder로 보내 `verify=carlos` 고정, `mfa-code`에 페이로드 위치를 두고 4자리 코드를 브루트포스한다.
5. 302 응답을 브라우저에 로드하고 My account로 들어가면 해결.

## 포인트

- `verify`로 2FA 대상 사용자를 지정할 수 있어, 내 1차 인증으로 남의 2FA 코드를 생성·무차별 대입할 수 있다.
- carlos는 스스로 로그인하지 않으므로 공격자가 코드 생성을 트리거해야 한다.
