# 암호화 오라클을 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

암호화 오라클을 이용한 인증 우회.

## 풀이

`notification` 쿠키는 암호화/복호화 오라클로 쓸 수 있다. 이를 이용해 `stay-logged-in` 쿠키를 복호화하고 관리자용으로 재암호화한다.

1. "Stay logged in"으로 로그인하고 댓글을 단다. `stay-logged-in` 쿠키가 암호화돼 있음을 확인.
2. 잘못된 이메일로 댓글 시 응답이 암호화된 `notification` 쿠키를 설정하고, 에러 메시지가 `email` 입력을 평문 반영함을 확인:
   - `POST /post/comment`의 `email` → 임의 평문을 **암호화**해 `Set-Cookie`로 반환(encrypt 오라클).
   - 후속 `GET /post?postId=x`의 `notification` 쿠키 → 임의 암호문을 **복호화**해 에러에 반영(decrypt 오라클).
3. decrypt 탭의 `notification`에 내 `stay-logged-in` 쿠키를 붙여 전송 → 평문 `username:timestamp` 형태가 드러난다.
4. 그 평문의 username을 `administrator`로 바꾼 값을 encrypt 오라클로 암호화한다(블록 정렬/패딩 보정 필요).
5. 생성한 암호문을 `stay-logged-in` 쿠키로 넣어 관리자로 로그인한다.

## 포인트

- 같은 암호화 로직을 encrypt/decrypt 양방향 오라클로 노출하면, 쿠키 평문을 조작·재암호화해 인증을 우회할 수 있다.
