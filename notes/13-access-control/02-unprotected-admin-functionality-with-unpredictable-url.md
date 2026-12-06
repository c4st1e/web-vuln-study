# 예측하기 어려운 URL에 있는 보호되지 않은 관리자 기능

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

예측 불가능한 URL의 관리자 패널 찾기.

## 풀이

페이지 JS 소스에 하드코딩된 관리자 경로가 있다. 그 URL로 접속.

## 포인트

- '추측 불가'는 보안이 아니다. 경로가 클라이언트에 노출됨.
