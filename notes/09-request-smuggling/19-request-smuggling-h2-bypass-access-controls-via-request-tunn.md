# HTTP/2 요청 터널링으로 접근 통제 우회하기

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

HTTP/2 요청 터널링으로 접근 통제 우회.

## 풀이

프론트가 재사용하는 연결에 터널링으로 숨긴 요청을 실어 /admin 등에 접근.

## 포인트

- 고급 랩. HTTP/2 tunnelling은 응답 분리가 어려워 blind하게 다룬다.
