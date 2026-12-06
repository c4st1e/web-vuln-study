# 캐시 키 인젝션

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-cache-key-injection)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키 인젝션.

## 풀이

키 생성에 쓰이는 입력에 구분자/인코딩을 주입해 키를 조작.

## 포인트

- 고급 랩. 캐시 키 구성 방식을 분석해야 한다.
