# 비표준 데이터 구조 스캔하기

- 원문: [Lab](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-scanning-non-standard-data-structures)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비표준 데이터 구조를 스캔한다.

## 풀이

세션 쿠키가 `username:token` 구조라 **첫 부분(평문 username)만 선택해 타겟 스캔**하면 그 입력 지점에서 저장형 XSS가 탐지된다.

1. 로그인 후 `GET /my-account?id=wiener` 요청의 세션 쿠키가 `wiener:토큰` 형태(콜론 구분)임을 확인 → 두 입력으로 취급될 수 있음.
2. 쿠키의 첫 부분 `wiener`만 드래그해 선택 → 우클릭 → **Scan selected insertion point** → OK.
3. Dashboard에서 약 1분 뒤(Collaborator 폴링 주기) 저장형 XSS 이슈가 보고됨을 확인.
4. 이슈의 Request를 Repeater로 보내고, Collaborator 페이로드로 관리자 쿠키를 탈취하는 저장형 XSS를 쿠키 첫 부분에 넣어 익스플로잇한다.

## 포인트

- 비표준 구조(콜론으로 나뉜 쿠키)에서 하위 필드만 insertion point로 지정해 스캔하면 숨은 취약점(저장형 XSS)을 빠르게 찾는다.
