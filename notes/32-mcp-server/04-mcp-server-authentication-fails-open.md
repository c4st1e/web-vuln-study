# 인증 실패 시 열린 채로 동작하는(fail-open) MCP 서버

- 원문: [Lab](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

인증 실패 시 열린 채로 동작(fail-open)하는 MCP 서버.

## 풀이

인증 토큰을 누락/무효화해도 서버가 요청을 허용하는지 시험.

## 포인트

- fail-open 설계 결함.
