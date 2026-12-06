# PHP 역직렬화용 커스텀 가젯 체인 만들기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

PHP 역직렬화용 커스텀 가젯 체인 제작.

## 풀이

소스의 매직 메서드(`__wakeup`,`__destruct` 등)를 엮어 임의 동작을 유도.

## 포인트

- 고급 랩. 클래스 간 호출 흐름을 직접 설계.
