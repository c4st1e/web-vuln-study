# CRLF 인젝션을 통한 HTTP/2 요청 분할

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-splitting-via-crlf-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

CRLF 주입으로 HTTP/2 요청을 분할한다.

## 풀이

H2 헤더 값에 `\r\n`을 주입해(Inspector에서 Shift+Return) 요청을 분할한다. 다운그레이드 때 프런트엔드가 헤더 끝에 `\r\n\r\n`을 붙이면서 밀반입 프리픽스가 완전한 요청이 되어 응답 큐가 오염된다.

1. `GET /x`(존재하지 않는 경로)로 Repeater, 프로토콜 HTTP/2.
2. 임의 헤더를 추가하고 값에 `\r\n`으로 요청을 분할:

```
Name:  foo
Value: bar\r\n
\r\n
GET /x HTTP/1.1\r\n
Host: YOUR-LAB-ID.web-security-academy.net
```

3. 보내면 큐가 오염된다. 약 5초 뒤 다시 보내 임의 응답을 당겨오고, 302(관리자 세션 쿠키)가 잡힐 때까지 반복한다.
4. 탈취한 쿠키로 관리자 접속.

> 200만 잡히고 302가 안 잡히면 평범한 요청 10개를 보내 커넥션을 리셋한 뒤 재시도.

## 포인트

- H2는 바이너리라 헤더에 CRLF가 "데이터"로 들어가지만, H1.1 다운그레이드 시 이것이 구분자로 해석돼 요청이 쪼개진다.
- 분할된 프리픽스가 완전한 요청이 되며 응답 큐 오염으로 이어진다.
