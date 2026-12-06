# HTTP/2 요청 터널링을 통한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-web-cache-poisoning-via-request-tunnelling)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

HTTP/2 요청 터널링으로 웹 캐시 오염.

## 풀이

터널링으로 헤더를 주입해 캐시되는 응답을 오염.

## 포인트

- 고급 랩. 터널링 + 캐시. 반사 지점과 캐시 조건을 함께 맞춘다.
