# 꺾쇠괄호·큰따옴표는 HTML 인코딩, 작은따옴표·백슬래시는 이스케이프된 onclick 이벤트 안의 Stored XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

onclick 이벤트 속성 안. 꺾쇠·큰따옴표 인코딩, 작은따옴표·백슬래시 이스케이프.

## 풀이

website 필드에 HTML 엔티티로 우회:

```
http://foo?&apos;-alert(1)-&apos;
```

## 포인트

- 속성 안에서는 HTML 엔티티가 먼저 디코딩되므로 `&apos;`로 따옴표를 만든다.
