# 알 수 없는 헤더를 이용한 표적 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

알 수 없는(비공개) unkeyed 헤더를 찾아 표적 오염.

## 풀이

Burp Param Miner로 unkeyed 헤더(예: `X-Host`)를 탐지 후 반영/캐시.

## 포인트

- 숨은 헤더 발견이 관건.
