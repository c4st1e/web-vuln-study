# 오염된 속성이 반사되지 않을 때 서버 측 프로토타입 오염 탐지하기

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/server-side/lab-detecting-server-side-prototype-pollution-without-polluted-property-reflection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

반사가 없을 때 서버 측 오염을 탐지.

## 풀이

반영되는 속성이 없어도 **상태 코드 오버라이드** 기법으로 서버 측 프로토타입 폴루션을 비파괴적으로 탐지한다.

1. 주소 변경 `POST /my-account/change-address`(JSON)를 Repeater로. `__proto__`에 임의 속성(`foo`)을 넣어도 응답에 반영 안 됨을 확인(= 반영 기반으로는 판단 불가).
2. JSON 문법을 일부러 깨면(쉼표 제거) 500 에러가 오는데, 에러 객체의 `status`가 400임을 확인.
3. 문법을 고치고 `status`를 400–599 범위의 값으로 오염:

```
"__proto__": { "status": 555 }
```

정상 응답이 돌아옴을 확인.
4. 다시 JSON 문법을 깨서 같은 에러를 유발 → 이번엔 응답의 `status`/`statusCode`가 주입한 555로 바뀜 → 프로토타입 오염 성공(랩 해결).

## 포인트

- 반영 속성이 없을 때, 에러 응답의 상태 코드처럼 "기본값으로 떨어지는" 프로퍼티를 오염시켜 그 변화를 탐지 신호로 쓴다.
