# HTTP/2 요청 터널링으로 접근 통제 우회하기

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

HTTP/2 요청 터널링으로 접근 통제 우회.

## 풀이

프런트엔드가 헤더 이름의 CRLF를 거르지 못하는 점(request tunnelling)을 이용해, 프런트엔드가 덧붙이는 클라이언트 인증 헤더를 응답 본문으로 새어 나오게 한다.

1. 헤더 이름에 CRLF를 넣어 Host를 밀반입하면 서버가 주입된 host를 처리(= CRLF 주입 가능) 확인:

```
Name:  foo: bar\r\nHost: abc
Value: xyz
```

2. 검색 기능이 검색어를 반영한다. `GET /?search=...`를 POST로 바꿔도 동작함을 확인한다.
3. 임의 헤더의 이름 필드에 큰 `Content-Length`와 추가 `search` 파라미터를 터널링으로 주입:

```
Name:  foo: bar\r\nContent-Length: 500\r\n\r\nsearch=x
Value: xyz
```

4. 본문의 원래 `search` 값 뒤에 임의 문자를 채워 요청 길이가 밀반입 `Content-Length`를 넘게 만든다.
5. 보내면 터널링된 요청에 프런트엔드가 붙인 인증 헤더가 검색 결과로 반사된다. 그 헤더를 복사해 관리자 요청에 붙여 접근 통제를 우회한다.

## 포인트

- Request tunnelling: 프런트엔드가 단일 커넥션에서 뒤 요청을 같은 백엔드 요청에 "터널"로 포함시킬 때, 반사 지점을 통해 프런트엔드가 덧붙인 내부 헤더를 읽어낼 수 있다.
