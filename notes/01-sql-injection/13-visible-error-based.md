# 에러 메시지가 보이는 에러 기반 SQLi

- 원문: [Lab](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based)
- 주제: SQL injection · 난이도: 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수는 인스턴스마다 다를 수 있으니 직접 확인하며 값을 맞추세요.

## 목표

DB 에러 메시지가 응답에 그대로 노출될 때, 메시지 안에 데이터를 실어 보낸다.

## 정찰

`TrackingId` 쿠키에 `'` 를 넣으면 에러 메시지가 응답에 보인다(PostgreSQL).

## 풀이

형변환 에러를 이용해 추출하려는 값을 에러 메시지에 노출시킨다.

```
xyz' AND CAST((SELECT password FROM users WHERE username='administrator') AS int)='1
```

"invalid input syntax for type integer: s3cr3t..." 처럼 비밀번호가 에러에 찍힌다.

## 포인트

- 긴 값은 에러 메시지 길이 제한에 잘릴 수 있다. 필요하면 `SUBSTRING` 으로 나눠 읽는다.
