# 이중 용도 엔드포인트의 허술한 분리

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-weak-isolation-on-dual-use-endpoint)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

이중 용도 엔드포인트의 허술한 분리.

## 풀이

비밀번호 변경 엔드포인트가 두 용도(본인/관리)로 쓰이며 격리가 약하다.

1. 로그인 후 비밀번호를 변경하고 `POST /my-account/change-password`를 Repeater로 본다.
2. `current-password` 파라미터를 **통째로 제거**하면 현재 비밀번호 없이도 변경이 성공한다.
3. 변경 대상이 `username` 파라미터로 결정되므로 `username=administrator`로 바꿔 전송한다.
4. 로그아웃 후 방금 설정한 비밀번호로 관리자 로그인 → 관리자 패널에서 carlos 삭제.

## 포인트

- 현재 비밀번호 검증이 "파라미터가 있을 때만" 수행되고, `username`으로 대상이 바뀌어 임의 사용자 비밀번호를 재설정.
