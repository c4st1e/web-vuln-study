# 경쟁 상태를 이용한 웹 셸 업로드

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

경쟁 상태로 웹 셸 업로드.

## 풀이

업로드 파일이 접근 가능한 폴더로 먼저 옮겨진 뒤 바이러스/타입 검사를 거치고, 검사 실패 시에만 삭제된다. 검사 완료 전 짧은 창에서 실행하는 레이스 컨디션이다.

1. 아바타 업로드 로직(`move_uploaded_file` 후 `checkViruses`/`checkFileType`, 실패 시 `unlink`)을 파악한다.
2. PHP 웹셸을 업로드한다(예: `<?php echo file_get_contents('/home/carlos/secret'); ?>`).
3. 업로드 요청과 웹셸 접근 요청(`GET /avatars/webshell.php`)을 **빠르게 연속** 전송한다 — 이 랩은 창이 넉넉해 Repeater 두 요청을 재빨리 보내도 성립한다(더 좁으면 Turbo Intruder로 병렬화).
4. 삭제되기 전 웹셸이 실행돼 secret이 반환되면 그 값을 제출한다.

## 포인트

- 검사-삭제 사이의 TOCTOU 창에서 임시로 접근 가능한 파일을 실행하는 레이스. 타입 검사가 "업로드 후"라 우회됨.
