# URL 정규화

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

URL 정규화 차이를 이용해 오염.

## 풀이

404 페이지가 경로를 반사하고, 캐시가 정규화 전/후를 다르게 처리하면 payload 경로를 캐시에 심는다.

```
/<script>alert(1)</script>   (인코딩 조정)
```

## 포인트

- 캐시와 서버의 경로 정규화 차이.
