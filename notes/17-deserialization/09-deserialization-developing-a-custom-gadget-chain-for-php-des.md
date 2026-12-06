# PHP 역직렬화용 커스텀 가젯 체인 만들기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

PHP 역직렬화용 커스텀 가젯 체인 제작.

## 풀이

`.php~` 백업으로 소스를 얻어 `__wakeup`/`__get` 매직 메서드 체인을 조립한다.

1. 세션 쿠키가 직렬화 PHP 객체임을 확인. `/cgi-bin/libs/CustomTemplate.php~`로 소스 획득.
2. 소스 분석:
   - `CustomTemplate.__wakeup()`이 `default_desc_type`과 `desc`로 새 `Product`를 만든다.
   - `DefaultMap.__get()`이 존재하지 않는 속성 접근 시 `call_user_func($callback, $name)`을 호출한다.
3. 가젯 체인: `CustomTemplate` 객체에서

```
CustomTemplate->default_desc_type = "rm /home/carlos/morale.txt";
CustomTemplate->desc = DefaultMap;
DefaultMap->callback = "exec"
```

4. 데이터 흐름상 `Product` 생성자가 `DefaultMap`에서 `default_desc_type`을 읽으려다 `__get` → `exec("rm /home/carlos/morale.txt")`가 실행된다.
5. 이 객체를 직렬화해 세션 쿠키로 보낸다.

## 포인트

- 매직 메서드(`__wakeup`, `__get`)와 `call_user_func`를 연결해 RCE 가젯 체인을 직접 구성.
- `.php~` 백업 파일 트릭으로 소스를 확보하는 것이 출발점.
