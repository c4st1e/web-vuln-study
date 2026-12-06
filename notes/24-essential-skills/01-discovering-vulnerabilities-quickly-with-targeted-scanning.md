# 표적 스캔으로 취약점 빠르게 찾기

- 원문: [Lab](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

표적 스캔으로 취약점을 빠르게 찾는다.

## 풀이

전체 자동 스캔 대신, 의심되는 요청/파라미터만 우클릭 → Scan으로 인서션 포인트를 지정해 스캔.

## 포인트

- 범위를 좁혀 시간을 아끼고 노이즈를 줄인다.
