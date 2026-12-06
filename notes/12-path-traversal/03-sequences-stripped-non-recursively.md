# 파일 경로 순회: 순회 문자열이 비재귀적으로 제거될 때

- 원문: [Lab](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

`../`가 비재귀적으로 한 번만 제거됨.

## 풀이

```
filename=....//....//....//etc/passwd
```

제거 후 다시 `../`가 된다.

## 포인트

- 중첩 표기로 1회 제거를 무력화.
