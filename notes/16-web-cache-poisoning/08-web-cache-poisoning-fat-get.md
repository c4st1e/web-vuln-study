# fat GET 요청을 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-fat-get)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

fat GET 요청으로 오염.

## 풀이

GET 요청 본문에 파라미터를 넣어 캐시 키를 회피하면서 응답에 반영.

```
GET /?param=x HTTP/1.1
...
param=<payload>
```

## 포인트

- 본문 파라미터가 쿼리를 덮어쓰는 서버 동작 필요.
