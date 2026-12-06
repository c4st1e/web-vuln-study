# 브라우저 API를 통한 클라이언트 측 프로토타입 오염

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/browser-apis/lab-prototype-pollution-client-side-prototype-pollution-via-browser-apis)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

브라우저 API를 통한 클라이언트 측 프로토타입 오염.

## 풀이

쿼리스트링으로 `Object.prototype`을 오염시키고, `transport_url` 가젯으로 DOM에 스크립트를 삽입한다.

1. 소스를 주입한다:

```
/?__proto__[foo]=bar
```

콘솔에서 `Object.prototype`에 `foo`가 생기면 소스 확인.
2. `searchLoggerConfigurable.js`에서 `config.transport_url`이 있으면 스크립트를 동적 append함을 확인. `transport_url`은 정의돼 있으나 `Object.defineProperty`로 `value`가 없게 막혀 있다 → `value`를 오염시킬 수 있다.
3. `value`를 오염시켜 가젯을 활성화:

```
/?__proto__[value]=foo
```

`src=foo`인 script가 삽입됨을 확인.
4. XSS PoC로 교체:

```
/?__proto__[value]=data:,alert(1);
```

## 포인트

- `transport_url`/`value` 가젯: prototype에 `value`를 주입하면 방어된 속성의 빈 자리를 채워 script `src`로 흘러 XSS.
