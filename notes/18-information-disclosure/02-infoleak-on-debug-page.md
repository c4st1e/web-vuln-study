# 디버그 페이지를 통한 정보 노출

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

디버그 페이지에서 환경 정보를 얻는다.

## 풀이

1. 홈을 방문한 뒤 Target > Site map에서 랩 최상위 항목을 우클릭 → Engagement tools > Find comments.
2. 홈페이지에 "Debug" 링크가 담긴 HTML 주석이 있고, `/cgi-bin/phpinfo.php`를 가리킨다.
3. 그 항목을 Repeater로 보내 요청하면 `phpinfo` 출력에 `SECRET_KEY` 환경변수가 노출된다.
4. "Submit solution"에 `SECRET_KEY`를 제출한다.

## 포인트

- HTML 주석에 남은 디버그 링크 → `phpinfo.php`가 환경변수·비밀을 통째로 노출. Find comments로 빠르게 발견.
