# 도구를 숨기기만 하고 제한하지 않는 MCP 서버

- 원문: [Lab](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

도구를 숨기기만 하고 제한하지 않는 MCP 서버.

## 풀이

숨겨진 도구 이름을 직접 지정해 호출.

```
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"hidden_debug","arguments":{"cmd":"..."}}}
```

## 포인트

- '숨김'은 접근 통제가 아니다.
