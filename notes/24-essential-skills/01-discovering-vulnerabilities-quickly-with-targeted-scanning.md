# 표적 스캔으로 취약점 빠르게 찾기

- 원문: [Lab](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

표적 스캔으로 취약점을 빠르게 찾는다.

## 풀이

> 이 랩은 "타겟 스캔으로 빠르게 취약점을 찾는" 연습용이라 공식 단계별 풀이가 제공되지 않는다. 아래는 권장 접근이다.

1. 의심 가는 요청(파라미터가 있는 엔드포인트)을 우클릭 → Scan → "Audit covered insertion points" 등으로 **타겟 스캔**을 돌린다.
2. 스캐너가 보고한 취약점 클래스를 확인한다(예: SQL 인젝션, XSS 등).
3. 해당 클래스의 Academy 토픽 기법으로 수동 검증·익스플로잇해 랩 목표(예: 데이터 추출/계정 탈취)를 달성한다.

## 포인트

- 전체 사이트 스캔 대신 특정 요청에 타겟 스캔을 걸어 빠르게 취약 지점을 좁히는 워크플로 연습.
- 스캐너 결과는 출발점일 뿐, 수동 검증으로 마무리한다.
