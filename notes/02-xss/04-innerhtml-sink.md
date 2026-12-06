# source가 location.search이고 sink가 innerHTML인 DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색어가 `innerHTML`로 들어간다. innerHTML은 `<script>`를 실행하지 않으므로 이벤트 핸들러를 쓴다.

## 풀이

```
<img src=x onerror=alert(1)>
```

## 포인트

- innerHTML sink → `onerror`/`onload` 같은 이벤트로 실행.
