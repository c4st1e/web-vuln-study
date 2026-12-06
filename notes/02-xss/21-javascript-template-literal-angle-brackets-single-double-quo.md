# 꺾쇠괄호·따옴표·백슬래시·백틱이 유니코드 이스케이프된 템플릿 리터럴 안의 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

템플릿 리터럴 안. 꺾쇠·따옴표·백슬래시·백틱이 모두 유니코드 이스케이프됨.

## 풀이

```
${alert(1)}
```

## 포인트

- 템플릿 리터럴의 `${}`는 그대로 평가되어 탈출이 필요 없다.
