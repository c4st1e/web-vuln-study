# 경쟁 상태를 이용한 웹 셸 업로드

- 원문: [Lab](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

경쟁 상태로 웹 셸 업로드.

## 풀이

검증 후 삭제/이동되기 전의 짧은 창에, 업로드와 실행 요청을 동시에 보낸다.

## 포인트

- 고급 랩. 업로드-검증-삭제 사이의 TOCTOU.
