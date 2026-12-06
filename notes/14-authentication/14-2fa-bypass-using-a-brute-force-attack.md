# 무차별 대입으로 2FA 우회하기

- 원문: [Lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

무차별 대입으로 2FA 우회.

## 풀이

2FA 코드를 2회 틀리면 로그아웃되므로, Burp 세션 핸들링 매크로로 매 요청 전 자동 재로그인시키며 4자리 코드를 브루트포스한다.

1. carlos로 로그인해 2FA 과정을 확인한다.
2. Settings > Sessions > Add로 세션 핸들링 규칙 추가. Scope를 Include all URLs로.
3. Rule Actions > Add > Run a macro. 매크로 레코더에서 다음 3요청 선택:

```
GET /login
POST /login
GET /login2
```

4. Test macro로 마지막 응답이 "4자리 코드 입력" 페이지인지 확인(= 매크로 정상).
5. `POST /login2`를 Intruder로 보내 `mfa-code`에 0000–9999 Numbers 페이로드, Resource pool 동시요청 1로 두고 공격. 매크로가 매 시도 전 자동 로그인한다.
6. 302 응답의 코드로 My account 진입.

## 포인트

- 코드 2회 실패 → 로그아웃 방어를, 세션 핸들링 매크로의 자동 재로그인으로 무력화해 전수 대입.
