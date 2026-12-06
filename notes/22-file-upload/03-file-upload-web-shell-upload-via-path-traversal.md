# 경로 순회를 이용한 웹 셸 업로드

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-path-traversal)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

경로 순회로 웹 셸을 실행 가능한 위치에 업로드.

## 풀이

```
filename="../shell.php"
```

저장 경로를 탈출해 실행 가능한 디렉터리에 둔다.

## 포인트

- 파일명 경로 순회 미검증.
