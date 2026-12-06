# 사용자 프로필에서 수정할 수 있는 사용자 권한(role)

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

프로필 업데이트로 역할 변경.

## 풀이

프로필 수정 요청(JSON)에 roleid 필드를 추가해 관리자 권한 획득.

```
{"email":"...","roleid":2}
```

## 포인트

- mass assignment 성격의 역할 상승.
