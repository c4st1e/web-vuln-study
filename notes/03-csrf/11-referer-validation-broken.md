# Referer 검증이 허술한 CSRF

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-broken)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Referer 검증이 허술함(부분 문자열 일치). Referer에 피해자 도메인을 포함시킨다.

## 풀이

공격 페이지 URL이나 쿼리에 피해자 도메인을 넣어 Referer에 포함되게 한다.

```
https://attacker.com/csrf?VICTIM-domain.net
```

그리고 `history.pushState`로 Referer 경로를 조정.

## 포인트

- Referer를 부분 문자열로만 검사하는 결함을 노린다.
