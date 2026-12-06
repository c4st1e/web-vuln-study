# H2.CL 요청 스머글링

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-h2-cl-request-smuggling)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

H2.CL 스머글링.

## 풀이

HTTP/2 요청에 Content-Length를 명시해 백엔드가 그 길이로 끊게 만들고 뒤에 요청을 숨긴다.

## 포인트

- 고급 랩. HTTP/2에서 CL은 원래 불필요하므로 이를 악용. Burp가 HTTP/2 kettle 전송 지원.
