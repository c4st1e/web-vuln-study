# DOM 기반 쿠키 조작

- 원문: [Lab](https://portswigger.net/web-security/dom-based/cookie-manipulation/lab-dom-cookie-manipulation)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

쿼리 값이 `document.cookie`로 저장되고, 그 쿠키가 다시 페이지에 반영되어 XSS.

## 풀이

쿠키에 payload를 심은 뒤 반영 지점에서 실행되게 한다.

```
?lastViewedProduct=https://x?'><script>print()</script>
```

## 포인트

- source → cookie → sink의 2단 흐름을 추적해야 한다.
