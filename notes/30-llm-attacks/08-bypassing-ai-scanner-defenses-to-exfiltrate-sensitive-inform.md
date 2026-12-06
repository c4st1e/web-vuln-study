# AI 스캐너 방어를 우회해 민감한 정보 유출하기

- 원문: [Lab](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

AI 스캐너 방어를 우회해 민감 정보 유출.

## 풀이

인젝션 탐지/스캐너를 우회하는 표현(난독화, 분할)으로 지시를 전달.

## 포인트

- 고급 랩. 방어 필터를 피하는 프롬프트 설계.
