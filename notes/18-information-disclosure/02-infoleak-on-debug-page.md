# 디버그 페이지를 통한 정보 노출

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

디버그 페이지에서 환경 정보를 얻는다.

## 풀이

`/robots.txt`나 콘텐츠 디스커버리로 디버그 페이지를 찾고, 환경변수/비밀을 확인.

## 포인트

- 디버그 토글/페이지가 운영에 남아 있는 결함.
