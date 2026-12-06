# Reflected DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

검색 결과가 JSON으로 반사되고 eval 류로 처리되는 Reflected DOM XSS.

## 풀이

```
\"-alert(1)}//
```

## 포인트

- JSON 문자열과 객체를 닫고 식을 주입. 실제 값은 DevTools로 흐름 확인 후 맞춘다.
