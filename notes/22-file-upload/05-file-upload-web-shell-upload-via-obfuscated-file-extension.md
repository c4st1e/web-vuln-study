# 난독화한 파일 확장자를 이용한 웹 셸 업로드

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-obfuscated-file-extension)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

난독화한 확장자로 웹 셸 업로드.

## 풀이

```
shell.php%00.jpg
shell.php.jpg   /  shell.pHp  /  이중 확장자
```

## 포인트

- 널 바이트/이중 확장자/대소문자 조합.
