# 클라이언트 측 디싱크(desync)

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

클라이언트 측 디싱크(client-side desync).

## 풀이

브라우저가 보내는 요청의 경계를 서버가 다르게 보게 만들어, 피해자 브라우저에서 후속 요청이 공격자 통제로 흐르게 한다.

## 포인트

- 고급 랩. 서버가 특정 POST의 본문을 무시하는 지점이 전제. PortSwigger의 전용 설명·스크립트 참고.
