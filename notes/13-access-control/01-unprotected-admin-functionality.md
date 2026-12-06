# 보호되지 않은 관리자 기능

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

보호되지 않은 관리자 패널로 사용자 삭제.

## 풀이

`/robots.txt`에서 `/administrator-panel`을 찾아 접속 후 carlos 삭제.

## 포인트

- 관리자 기능이 인증 없이 노출된 경우.
