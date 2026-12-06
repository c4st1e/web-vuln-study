# 서드파티 라이브러리의 클라이언트 측 프로토타입 오염

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서드파티 라이브러리를 통한 클라이언트 측 오염.

## 풀이

취약한 라이브러리(예: 특정 버전)의 병합 함수를 통해 prototype을 오염.

## 포인트

- 라이브러리 식별 후 알려진 가젯을 사용.
