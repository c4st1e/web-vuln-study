# 큰따옴표가 HTML 인코딩된 앵커 href 속성 안의 Stored XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

댓글의 website(URL) 필드가 앵커 href에 들어가고 큰따옴표는 인코딩된다.

## 풀이

website 값에 `javascript:` URL을 넣는다.

```
javascript:alert(1)
```

## 포인트

- 따옴표를 못 써도 href 자체가 공격자 제어이므로 스킴만 바꾸면 된다.
