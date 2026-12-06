# 이메일 주소 파싱 차이로 접근 통제 우회하기

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-bypassing-access-controls-using-email-address-parsing-discrepancies)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

이메일 주소 파싱 차이로 접근 통제 우회.

## 풀이

등록 시 `@ginandjuice.shop` 도메인만 허용. 서버 검증이 UTF-7 인코딩된 encoded-word를 걸러내지 못하는 점을 이용한다.

1. `foo@exploit-server.net` 등록 시 도메인 제한 에러를 확인한다.
2. ISO-8859-1/UTF-8 Q 인코딩(`=?...?q?...?=`)은 차단되지만, UTF-7은 통과함을 확인:

```
=?utf-7?q?&AGEAYgBj-?=foo@ginandjuice.shop   → 에러 없음
```

3. UTF-7로 `@`와 공백을 인코딩해, 검증은 `@ginandjuice.shop`으로 통과하되 메일 서버는 내 익스플로잇 주소로 해석하게 만든다:

```
=?utf-7?q?attacker&AEA-[YOUR-EXPLOIT-SERVER_ID]&ACA-?=@ginandjuice.shop
```

(=`attacker@[YOUR-EXPLOIT-SERVER-ID] ?=@ginandjuice.shop`, `@`=`&AEA-`, 공백=`&ACA-`)
4. 이메일 클라이언트에서 확인 메일을 받아 링크로 계정을 활성화한다.
5. My account 로그인 → Admin panel → carlos 삭제.

## 포인트

- 이메일 파싱 불일치: 검증기와 메일 전송기가 encoded-word(UTF-7)를 다르게 해석해 도메인 검증을 우회.
