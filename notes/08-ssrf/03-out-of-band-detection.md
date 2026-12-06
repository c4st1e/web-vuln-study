# OOB 탐지를 이용한 Blind SSRF

- 원문: [Lab](https://portswigger.net/web-security/ssrf/blind/lab-out-of-band-detection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

응답에 아무 반영이 없음(blind). OOB로 SSRF 확인.

## 풀이

Referer 등 서버가 요청하는 헤더에 Collaborator 주소를 넣는다.

```
Referer: http://COLLABORATOR/
```

## 포인트

- 서버가 외부로 요청을 보내는지 Collaborator 로그로만 확인.
