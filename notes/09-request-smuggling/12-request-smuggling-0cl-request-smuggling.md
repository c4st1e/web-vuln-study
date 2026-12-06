# 0.CL 요청 스머글링

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/advanced/lab-request-smuggling-0cl-request-smuggling)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

0.CL 스머글링.

## 풀이

프론트가 본문 없음(0)으로 보는데 백엔드는 CL로 본문을 기대하게 만들어 뒤 요청을 끌어들인다.

## 포인트

- 고급 랩. 최신 변종으로 타이밍 기반 탐지가 필요. PortSwigger 설명을 따라 단계적으로.
