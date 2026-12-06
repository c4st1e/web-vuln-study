# 작은따옴표와 백슬래시가 이스케이프된 JavaScript 문자열 안의 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

JS 문자열에서 작은따옴표·백슬래시가 이스케이프된다. 꺾쇠는 안 막히므로 스크립트 탈출.

## 풀이

```
</script><script>alert(1)</script>
```

## 포인트

- 문자열 이스케이프를 우회하는 대신 `<script>` 블록 자체를 닫아 버린다.
