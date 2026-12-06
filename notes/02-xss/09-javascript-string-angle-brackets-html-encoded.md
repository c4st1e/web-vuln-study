# 꺾쇠괄호가 HTML 인코딩된 JavaScript 문자열 안의 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색어가 JS 문자열 리터럴 안에 들어가고 꺾쇠는 인코딩된다. 문자열을 탈출.

## 풀이

```
'-alert(1)-'
';alert(1)//
```

## 포인트

- `</script>`를 못 쓰므로 JS 문자열 자체를 닫고 식을 이어 붙인다.
