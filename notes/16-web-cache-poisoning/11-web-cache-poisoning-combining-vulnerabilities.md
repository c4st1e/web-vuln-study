# 여러 웹 캐시 포이즈닝 취약점 조합하기

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

여러 캐시 오염 취약점을 연쇄.

## 풀이

한 헤더로 다른 헤더/동작을 끌어내 최종 XSS까지 연결.

## 포인트

- 고급 랩. 단계별 반영을 체인으로 구성.
