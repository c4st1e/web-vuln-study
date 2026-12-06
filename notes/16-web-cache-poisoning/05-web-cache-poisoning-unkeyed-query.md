# 캐시 키에 없는 쿼리 문자열을 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키에 없는 쿼리 문자열로 오염.

## 풀이

쿼리 파라미터가 캐시 키에 포함되지 않아(unkeyed query), 쿼리로 주입한 XSS가 캐시된 응답에 남는다.

1. 홈 `GET /`가 캐시 오라클임을 확인하고 Repeater로 보낸다.
2. 임의 쿼리 파라미터를 넣어도 캐시 hit → 쿼리가 키에 없음을 확인. `Origin` 헤더를 cache-buster로 사용(이건 키에 포함됨).
3. cache miss 때 주입 파라미터가 반영됨을 확인. 응답이 캐시되면 쿼리를 빼도 반영이 남는다.
4. 반사 문자열을 탈출하는 XSS 주입:

```
GET /?evil='/><script>alert(1)</script>
```

5. 반영 + `X-Cache: hit`가 될 때까지 재전송해 캐시를 오염시킨다.

## 포인트

- 쿼리가 unkeyed면 "키에 없는" 입력으로 캐시를 오염시켜, 쿼리 없는 기본 URL 방문자에게 XSS가 전달된다.
- `Origin` 같은 keyed 헤더를 cache-buster로 활용.
