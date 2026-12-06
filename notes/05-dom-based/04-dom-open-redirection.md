# DOM 기반 오픈 리다이렉션

- 원문: [Lab](https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

`?url=` 값이 검증 없이 `location`으로 쓰여 오픈 리다이렉트.

## 풀이

```
?url=https://evil.com
```

## 포인트

- 그 자체로도 피싱에 쓰이고, 다른 공격의 발판이 된다.
