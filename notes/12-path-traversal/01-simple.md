# 파일 경로 순회: 단순한 경우

- 원문: [Lab](https://portswigger.net/web-security/file-path-traversal/lab-simple)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

이미지 로드 파라미터로 `/etc/passwd`를 읽는다.

## 풀이

```
filename=../../../etc/passwd
```

## 포인트

- 방어가 없는 기본형.
