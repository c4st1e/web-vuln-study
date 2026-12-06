# UNION 공격: 다른 테이블 데이터 가져오기

- 원문: [Lab](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)
- 주제: SQL injection · 난이도: 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수는 인스턴스마다 다를 수 있으니 직접 확인하며 값을 맞추세요.

## 목표

users 테이블에서 administrator의 username/password를 가져와 로그인한다.

## 풀이

컬럼이 2개이고 둘 다 문자열이다.

```
' UNION SELECT username, password FROM users--
```

응답 표에 모든 사용자의 자격 증명이 나온다. administrator 행의 비밀번호로 로그인.

## 포인트

- 컬럼 수와 타입(둘 다 텍스트)이 이미 맞으므로 바로 테이블을 지정해 뽑을 수 있다.
