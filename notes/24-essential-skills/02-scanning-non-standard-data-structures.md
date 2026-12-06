# 비표준 데이터 구조 스캔하기

- 원문: [Lab](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-scanning-non-standard-data-structures)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

비표준 데이터 구조를 스캔한다.

## 풀이

Base64/직렬화/중첩 JSON 등 안쪽 값을 디코드·평탄화한 뒤, 각 필드를 인서션 포인트로 지정해 스캔/퍼징.

```
data=eyJpZCI6IjEifQ==  →  {"id":"1"}  →  {"id":"1'"}  → 재인코딩 전송
```

## 포인트

- 인코딩을 벗겨야 스캐너가 내부 취약점을 본다.
