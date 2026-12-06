# 인증에 MCP 세션 ID를 쓰는 경우

- 원문: [Lab](https://portswigger.net/web-security/mcp/lab-mcp-session-id-used-for-authentication)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

인증에 MCP 세션 ID를 오용.

## 풀이

세션 ID를 인증 수단으로 쓰면, 그 값을 획득/추측해 타인 세션으로 동작.

## 포인트

- 세션 ID는 인증이 아니다.
