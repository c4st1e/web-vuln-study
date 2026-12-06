# 직렬화된 객체 수정하기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

직렬화된 세션 객체를 수정해 관리자 권한 획득.

## 풀이

PHP 직렬화 쿠키를 디코드해 `admin` 필드를 true로.

```
O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:1;}
```

base64 재인코딩해 쿠키로 전송.

## 포인트

- 서명 없는 직렬화 객체는 변조 가능.
