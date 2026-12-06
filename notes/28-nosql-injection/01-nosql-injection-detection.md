# NoSQL 인젝션 탐지하기

- 원문: [Lab](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

NoSQL 인젝션을 탐지.

## 풀이

특수문자로 동작 변화를 관찰.

```
'    "    \    ;    {}
category=Gifts'||'1'=='1
```

## 포인트

- 구문 깨짐/항상 참 반응으로 탐지.
