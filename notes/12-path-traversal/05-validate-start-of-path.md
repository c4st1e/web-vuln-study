# 파일 경로 순회: 경로 시작 부분을 검증할 때

- 원문: [Lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

경로가 특정 접두사로 시작해야 한다는 검증.

## 풀이

```
filename=/var/www/images/../../../etc/passwd
```

## 포인트

- 기대 접두사 뒤에 `../`를 이어 붙인다.
