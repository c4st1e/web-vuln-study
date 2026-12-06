# AI 에이전트로 민감한 정보 유출하기

- 원문: [Lab](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-sensitive-information-exfiltration)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

AI 에이전트로 민감 정보 유출.

## 풀이

에이전트가 접근 가능한 데이터를 외부로 전송하도록 유도(간접 인젝션 포함).

## 포인트

- 에이전트가 신뢰 경계를 넘는 데이터 접근/전송.
