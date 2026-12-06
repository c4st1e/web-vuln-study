# 캐시 키에 없는 쿼리 문자열을 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키에 없는 쿼리 문자열로 오염.

## 풀이

쿼리 문자열 전체가 unkeyed라면, 홈페이지 등에 payload를 담은 쿼리로 캐시를 오염.

## 포인트

- 키 생성 로직이 쿼리를 무시하는 경우.
