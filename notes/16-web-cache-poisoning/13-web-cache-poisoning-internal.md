# 내부 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-internal)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

내부 캐시 오염.

## 풀이

애플리케이션 내부 캐시 계층을 겨냥해 오염된 응답을 저장시킨다.

## 포인트

- 고급 랩. 외부 캐시가 아닌 내부 계층이 표적.
