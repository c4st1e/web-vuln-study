# 오염된 속성이 반사되지 않을 때 서버 측 프로토타입 오염 탐지하기

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/server-side/lab-detecting-server-side-prototype-pollution-without-polluted-property-reflection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

반사가 없을 때 서버 측 오염을 탐지.

## 풀이

오염으로 서버 동작/상태 코드/파라미터 처리가 바뀌는 사이드이펙트를 관찰한다.

```
{"__proto__":{"status":555}}  → 비정상 상태 코드로 확인
```

## 포인트

- 반영이 없어도 동작 변화로 탐지.
