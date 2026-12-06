# AI 에이전트로 파괴적인 작업 수행시키기

- 원문: [Lab](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-indirect-prompt-injection-via-ai-powered-scan)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

AI 에이전트로 파괴적 작업 수행.

## 풀이

에이전트에게 권한 밖 파괴적 동작(삭제 등)을 수행하도록 유도/우회.

## 포인트

- 에이전트의 도구 권한이 과도하고 확인 단계가 없음.
