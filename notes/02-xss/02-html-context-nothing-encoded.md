# 아무것도 인코딩되지 않은 HTML 컨텍스트의 Stored XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

댓글 기능에 저장되는 값이 그대로 렌더링된다(Stored). 댓글을 보는 사용자에게서 실행.

## 풀이

댓글 본문에 삽입하고 글을 올린다.

```
<script>alert(1)</script>
```

## 포인트

- Stored는 저장 후 해당 글을 여는 모두에게 실행된다.
