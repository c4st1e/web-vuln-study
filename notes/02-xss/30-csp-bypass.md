# CSP로 보호된 Reflected XSS: CSP 우회

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

CSP가 걸려 있지만 CSP 설정을 우회할 여지가 있다.

## 풀이

반사되는 파라미터가 CSP에 영향을 주거나, 허용된 출처/JSONP를 악용해 스크립트를 로드한다.

## 포인트

- 고급 랩. 해당 랩의 CSP 지시문을 분석해 허용된 경로(예: 신뢰 도메인의 JSONP)를 찾는 것이 핵심.
