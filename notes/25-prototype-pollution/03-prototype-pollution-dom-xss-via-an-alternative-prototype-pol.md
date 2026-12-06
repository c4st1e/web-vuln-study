# 다른 프로토타입 오염 경로를 통한 DOM XSS

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-dom-xss-via-an-alternative-prototype-pollution-vector)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

다른 프로토타입 오염 경로로 DOM XSS.

## 풀이

`constructor.prototype` 경로나 다른 파라미터 파서를 통해 오염.

```
?__proto__.gadget=...  /  ?constructor[prototype][gadget]=...
```

## 포인트

- `__proto__`가 막히면 constructor 경로를 시도.
