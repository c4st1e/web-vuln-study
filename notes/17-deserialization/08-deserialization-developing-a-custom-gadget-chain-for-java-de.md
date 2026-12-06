# Java 역직렬화용 커스텀 가젯 체인 만들기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Java 역직렬화용 커스텀 가젯 체인을 직접 제작.

## 풀이

제공된 소스에서 직렬화 가능 클래스와 호출 가능한 메서드를 찾아 체인을 조립.

## 포인트

- 고급 랩. 소스 분석 기반 체인 설계.
