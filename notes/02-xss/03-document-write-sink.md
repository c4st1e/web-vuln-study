# source가 location.search이고 sink가 document.write인 DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색어가 `document.write`로 이미지 src 안에 들어간다. 속성을 탈출해 실행.

## 풀이

```
"><svg onload=alert(1)>
```

## 포인트

- src 속성 안이므로 `">`로 먼저 태그/속성을 닫고 새 요소를 넣는다.
