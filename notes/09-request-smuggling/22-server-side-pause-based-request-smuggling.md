# 서버 측 일시정지(pause) 기반 요청 스머글링

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/browser/pause-based-desync/lab-server-side-pause-based-request-smuggling)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서버 측 pause 기반 요청 스머글링.

## 풀이

요청 전송 중 의도적 지연으로 프론트/백엔드의 타임아웃·버퍼 처리 차이를 악용.

## 포인트

- 고급 랩. 타이밍이 핵심이라 자동화 도구/스크립트가 필요하다.
