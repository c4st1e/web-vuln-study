# 요청 파라미터로 제어되는 사용자 ID: 비밀번호 노출

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

사용자 ID 파라미터로 비밀번호가 노출됨.

## 풀이

1. 제공된 자격증명으로 로그인해 계정 페이지를 연다.
2. URL의 `id` 파라미터를 `administrator`로 바꾼다.
3. 응답(Burp에서 확인)에 관리자의 비밀번호가 포함돼 있다(계정 페이지가 비밀번호를 입력 필드 value로 미리 채움).
4. 관리자로 로그인해 carlos를 삭제한다.

## 포인트

- 계정 페이지가 비밀번호를 평문으로 폼에 렌더링하고, `id`로 임의 사용자를 조회할 수 있어 비밀번호가 노출.
