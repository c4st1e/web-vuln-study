# 클라이언트 측 디싱크(desync)

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

클라이언트 측 디싱크(client-side desync).

## 풀이

클라이언트 측 디싱크(CSD): 서버가 특정 엔드포인트에서 `Content-Length`를 무시하는 점을 이용해, 피해자 브라우저가 보낸 평범한 요청 뒤에 밀반입 프리픽스를 이어 붙인다.

1. `/`가 `/en`으로 리다이렉트됨을 확인한다. `GET /`를 Repeater로 보내고 Update Content-Length를 끈 뒤 POST로 바꿔 `Content-Length: 1`인데 본문은 비워 보낸다 → 서버가 본문을 기다리지 않고 즉시 응답하면 CL 무시(디싱크 벡터) 확인.
2. Update Content-Length를 다시 켜고 밀반입 프리픽스를 넣는다:

```
POST / HTTP/1.1
Host: YOUR-LAB-ID.h1-web-security-academy.net
Connection: keep-alive
Content-Length: CORRECT

GET /hopefully404 HTTP/1.1
Foo: x
```

뒤에 평범한 `GET /`를 같은 그룹에 넣고 단일 커넥션 순차 전송 → 두 번째 응답이 404면 디싱크 성립.
3. 익스플로잇 서버에서 `fetch`로 피해자 브라우저가 공격 도메인에 먼저 요청을 보내게 하고, 그 커넥션에 밀반입 프리픽스를 심어 피해자의 다음 요청을 오염시킨다(세션 쿠키 탈취/저장형 XSS 트리거).

## 포인트

- 서버 측 디싱크와 달리 CSD는 피해자 **브라우저**의 커넥션을 오염시킨다(별도 프런트엔드 불필요).
- CL을 무시하는 엔드포인트가 트리거이며, `fetch`로 교차 출처 커넥션을 재사용시키는 것이 핵심.
