# NoSQL 연산자 인젝션으로 알 수 없는 필드 빼내기

- 원문: [Lab](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-extract-unknown-fields)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

연산자 인젝션으로 알 수 없는 필드를 추출.

## 풀이

`$where`나 조건 연산자로 숨은 필드의 존재/값을 추론.

```
{"username":"admin","$where":"this.password.match(/^a/)"}
```

## 포인트

- 필드명을 모를 때 JS 조건으로 탐색.
