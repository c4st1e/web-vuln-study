# Referer 검증이 헤더 존재 여부에 따라 달라지는 CSRF

- 원문: [Lab](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Referer 검증이 '헤더가 있을 때만' 동작. Referer를 제거해 우회.

## 풀이

공격 페이지에 다음을 넣어 Referer를 보내지 않게 한다.

```
<meta name="referrer" content="no-referrer">
```

## 포인트

- Referer 부재 시 검증을 건너뛰는 결함.
