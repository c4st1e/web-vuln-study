# 아무것도 인코딩되지 않은 HTML 컨텍스트의 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색창에 넣은 값이 인코딩 없이 그대로 응답에 반사된다. alert를 띄운다.

## 풀이

```
<script>alert(1)</script>
```

검색 파라미터에 그대로 넣으면 실행된다.

## 포인트

- 가장 기본형. 특수문자 필터가 전혀 없는 HTML 본문 컨텍스트.
