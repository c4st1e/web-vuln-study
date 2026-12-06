# 브라우저 API를 통한 클라이언트 측 프로토타입 오염

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis/lab-prototype-pollution-client-side-prototype-pollution-via-browser-apis)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

브라우저 API를 통한 클라이언트 측 프로토타입 오염.

## 풀이

URL 쿼리로 `__proto__`에 가젯을 주입하고, 그 속성이 쓰이는 sink로 흐르게 한다.

```
?__proto__[gadget]=payload
```

## 포인트

- source→병합→prototype 경로를 추적.
