# HTTP 요청 스머글링: TE 헤더 난독화하기

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/lab-obfuscating-te-header)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

TE 헤더를 난독화해 TE.TE를 성립시킨다.

## 풀이

한쪽만 인식하도록 TE를 변형한다.

```
Transfer-Encoding: xchunked
Transfer-Encoding:[tab]chunked
Transfer-Encoding
 : chunked
```

## 포인트

- 둘 중 하나만 TE를 무시하게 만드는 것이 목표.
