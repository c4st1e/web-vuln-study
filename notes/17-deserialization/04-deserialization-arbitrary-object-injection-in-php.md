# PHP의 임의 객체 인젝션

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

PHP에서 임의 객체 주입으로 RCE/파일 조작.

## 풀이

세션 쿠키가 직렬화 PHP 객체다. `.php~` 백업으로 소스를 읽어 `__destruct()`가 `unlink()`를 호출하는 클래스를 찾고, 그 속성을 삭제 대상 파일로 설정한 객체를 주입한다.

1. 로그인 후 세션 쿠키가 직렬화 PHP 객체임을 확인한다.
2. 사이트맵의 `/libs/CustomTemplate.php`를 Repeater로 보내 파일명에 `~`를 붙여 소스를 읽는다(`/libs/CustomTemplate.php~`).
3. 소스에서 `CustomTemplate`의 `__destruct()`가 `lock_file_path` 속성에 `unlink()`를 호출함을 확인.
4. Decoder에서 PHP 직렬화 문법으로 그 속성을 삭제 대상으로 세팅한 객체를 만든다(타입 라벨·길이 정확히):

```
O:14:"CustomTemplate":1:{s:14:"lock_file_path";s:23:"/home/carlos/morale.txt";}
```

5. Base64 + URL 인코딩해 세션 쿠키로 교체 후 전송 → 역직렬화 시 `__destruct()`가 자동 호출돼 파일이 삭제된다.

## 포인트

- 임의 객체 주입: 공격자가 위험한 매직 메서드(`__destruct`→`unlink`)를 가진 클래스의 객체를 직렬화해 넣어 파일 삭제.
- 길이 지시자(`s:23`)는 실제 문자열 길이와 반드시 일치해야 한다.
