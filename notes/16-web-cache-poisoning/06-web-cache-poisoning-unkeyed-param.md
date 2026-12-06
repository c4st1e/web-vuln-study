# 캐시 키에 없는 쿼리 파라미터를 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-param)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키에 없는 특정 쿼리 파라미터로 오염.

## 풀이

`utm_content` 등 키에서 제외된 파라미터에 payload.

```
/?utm_content='/><script>...</script>
```

## 포인트

- Param Miner로 unkeyed 파라미터 식별.
