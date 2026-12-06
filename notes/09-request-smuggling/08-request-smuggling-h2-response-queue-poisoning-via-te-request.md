# H2.TE 요청 스머글링을 통한 응답 큐 오염

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/response-queue-poisoning/lab-request-smuggling-h2-response-queue-poisoning-via-te-request-smuggling)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

H2.TE로 응답 큐를 오염시킨다.

## 풀이

HTTP/2 요청에 TE를 숨겨 다운그레이드 시 스머글링을 일으키고, 응답 큐를 어긋나게 해 다른 사용자가 공격자 응답을 받게 한다.

## 포인트

- 고급 랩. HTTP/2 → HTTP/1 다운그레이드 경로가 전제. 정확한 조정은 Repeater(HTTP/2)로.
