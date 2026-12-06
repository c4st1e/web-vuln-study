# 꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표는 이스케이프된 JavaScript 문자열 안의 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

꺾쇠·큰따옴표 인코딩 + 작은따옴표 이스케이프. 백슬래시는 처리 안 됨.

## 풀이

```
\'-alert(1)//
```

보낸 `\`가 그들이 넣는 `\'`와 합쳐져 이스케이프가 무력화된다.

## 포인트

- 이스케이프 문자 자체를 공격해 따옴표를 되살린다.
