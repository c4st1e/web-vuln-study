# CRLF 인젝션을 통한 HTTP/2 요청 스머글링

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-smuggling-via-crlf-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

HTTP/2 헤더에 CRLF를 주입해 스머글링.

## 풀이

HTTP/2 헤더 이름/값에 `\r\n`을 넣어 다운그레이드 시 새 헤더/요청으로 분리되게 한다.

```
foo: bar\r\nTransfer-Encoding: chunked
```

## 포인트

- 고급 랩. Burp의 HTTP/2 inspector에서 CRLF를 직접 삽입.
