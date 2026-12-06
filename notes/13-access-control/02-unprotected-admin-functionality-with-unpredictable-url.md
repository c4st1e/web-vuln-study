# 예측하기 어려운 URL에 있는 보호되지 않은 관리자 기능

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

예측 불가능한 URL의 관리자 패널 찾기.

## 풀이

1. 홈페이지 소스(브라우저 개발자도구 또는 Burp)를 본다.
2. 페이지에 포함된 JavaScript가 관리자 패널의 URL을 하드코딩해 노출한다.
3. 그 URL로 관리자 패널에 접속해 carlos를 삭제한다.

## 포인트

- URL이 추측 불가해도 클라이언트 측 JS에 그대로 박혀 있으면 소스만 봐도 노출된다. 통제가 없으면 접근 가능.
