# 직렬화된 데이터 타입 수정하기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-data-types)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

직렬화 데이터 타입을 바꿔 로직 우회.

## 풀이

PHP 7.x 이하의 느슨한 비교(`==`)를 노린다. 세션 쿠키의 직렬화 객체에서 username을 administrator로, access token을 문자열이 아닌 정수 `0`으로 바꾼다(타입 라벨 `s`→`i`, username 길이 값도 함께 수정).

```
O:4:"User":2:{s:8:"username";s:13:"administrator";s:12:"access_token";i:0;}
```

그 뒤 요청 경로를 `/admin`으로 바꿔 관리자 패널에 접근한다.

## 포인트

- PHP 7.x에서 `0 == "임의문자열"`이 참이 되는 타입 저글링을 악용. 문자열 길이 값(`s:13`, `s:12`)도 실제 값에 맞춰야 한다.
