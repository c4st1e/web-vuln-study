# Content-Type 제한을 우회한 웹 셸 업로드

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Content-Type 제한을 우회한 웹 셸 업로드.

## 풀이

요청의 Content-Type을 이미지로 위조.

```
Content-Disposition: ...; filename="shell.php"
Content-Type: image/jpeg
```

## 포인트

- MIME만 검사하는 결함.
