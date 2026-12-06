# Host 헤더를 이용한 인증 우회

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Host 헤더로 인증 우회(관리자 패널 접근).

## 풀이

관리자 페이지가 특정 Host에서만 접근 가능하면 그 값으로 바꾼다.

```
Host: localhost
```

## 포인트

- Host를 신뢰 경계로 쓰는 결함.
