# 캐시 키에 없는 쿠키를 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-cookie)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키에 없는 쿠키로 오염.

## 풀이

`fehost` 쿠키 값이 응답의 JS 문자열에 반영되는데, 이 쿠키가 캐시 키에 포함되지 않는다(unkeyed).

1. 홈을 열어 `fehost=prod-cache-01` 쿠키가 응답의 큰따옴표 JS 객체 안에 반영됨을 확인한다.
2. Repeater로 보내 cache-buster 쿼리 파라미터를 추가하고, `fehost` 값을 임의 문자열로 바꿔 반영을 확인한다.
3. XSS 페이로드를 쿠키에 넣는다:

```
fehost=someString"-alert(1)-"someString
```

4. 응답에 페이로드가 반영되고 `X-Cache: hit`가 뜰 때까지 재전송한다.
5. cache-buster를 제거하고 재전송해 정식 캐시를 오염시키면, 피해자 방문 시 `alert()`가 실행된다.

## 포인트

- unkeyed 쿠키가 응답에 반영되면, 그 값으로 캐시를 오염시켜 모든 방문자에게 XSS를 전파.
