# 파라미터 클로킹(cloaking)

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-param-cloaking)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

파라미터 클로킹으로 방어 우회.

## 풀이

`;`로 파라미터를 숨겨 캐시/서버가 다르게 파싱하게 한다.

```
/?utm_content=x;callback=alert(1)
```

## 포인트

- 구분자 파싱 차이를 악용.
