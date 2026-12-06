# CRLF 인젝션을 통한 HTTP/2 요청 분할

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-request-splitting-via-crlf-injection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

CRLF 주입으로 HTTP/2 요청을 분할한다.

## 풀이

헤더 값에 CRLF + 완전한 두 번째 요청을 넣어 분할.

## 포인트

- 고급 랩. request splitting은 두 번째 요청이 완전한 형태여야 한다.
