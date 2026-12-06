# HTTP 요청 스머글링으로 다른 사용자의 요청 가로채기

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/exploiting/lab-capture-other-users-requests)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

다른 사용자의 요청을 가로챈다.

## 풀이

숨긴 요청을 댓글 등 저장 기능으로 만들어, 다음 사용자의 요청이 그 파라미터 값으로 저장되게 한다.

```
0

POST /post/comment HTTP/1.1
Content-Length: 400
...
comment=
```

저장된 댓글에 피해자 요청(쿠키 포함)이 담긴다.

## 포인트

- 길이를 크게 잡아 다음 요청 전체를 캡처.
