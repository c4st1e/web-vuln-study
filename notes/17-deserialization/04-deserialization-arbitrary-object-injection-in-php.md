# PHP의 임의 객체 인젝션

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

PHP에서 임의 객체 주입으로 RCE/파일 조작.

## 풀이

소스에 노출된 위험 클래스(예: CustomTemplate)의 객체를 직렬화해 주입, `__destruct`가 파일을 삭제하게 한다.

## 포인트

- 공격자가 임의 클래스의 객체를 만들어 넣을 수 있는 결함.
