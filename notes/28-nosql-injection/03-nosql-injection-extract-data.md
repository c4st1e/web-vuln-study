# NoSQL 인젝션으로 데이터 빼내기

- 원문: [Lab](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-data)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

NoSQL 인젝션으로 데이터 추출.

## 풀이

`$regex`로 값을 한 글자씩 확인.

```
{"username":{"$regex":"^admin"}, ...}
```

## 포인트

- 참/거짓 반응을 보며 regex를 좁힌다.
