# 허술한 입력 정제를 통한 클라이언트 측 프로토타입 오염

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-via-flawed-sanitization)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

허술한 입력 정제를 우회하는 클라이언트 측 오염.

## 풀이

`__proto__`를 1회 제거하면 `__pro__proto__to__` 같은 중첩으로 우회.

## 포인트

- 비재귀 제거를 중첩 키로 뚫는다.
