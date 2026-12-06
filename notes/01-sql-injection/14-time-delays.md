# Blind SQLi: 시간 지연

- 원문: [Lab](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)
- 주제: SQL injection · 난이도: 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수는 인스턴스마다 다를 수 있으니 직접 확인하며 값을 맞추세요.

## 목표

응답 내용·코드에 아무 차이가 없을 때, **응답 시간**으로 인젝션 가능 여부를 확인한다.

## 풀이

PostgreSQL에서 `pg_sleep` 으로 지연을 건다.

```
xyz'||pg_sleep(10)--
```

응답이 10초 늦게 오면 인젝션이 실행된 것이다.

## 포인트

- DB별 지연 함수: PostgreSQL `pg_sleep(10)`, MySQL `SLEEP(10)`, MSSQL `WAITFOR DELAY '0:0:10'`, Oracle `dbms_pipe.receive_message(('a'),10)`.
