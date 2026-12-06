# location.search source와 jQuery 앵커 href 속성 sink의 DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색어가 jQuery로 앵커 `href` 속성에 들어간다. `javascript:` 스킴으로 실행.

## 풀이

검색 파라미터를 `javascript:alert(1)`로 두고, 해당 'back' 링크를 클릭.

```
?returnPath=javascript:alert(1)
```

## 포인트

- href sink는 `javascript:` URL로 악용.
