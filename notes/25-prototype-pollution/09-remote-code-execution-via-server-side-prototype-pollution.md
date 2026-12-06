# 서버 측 프로토타입 오염을 통한 원격 코드 실행

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서버 측 프로토타입 오염으로 RCE.

## 풀이

`child_process` 실행 옵션 등을 오염시켜 명령 실행으로 연결.

```
{"__proto__":{"NODE_OPTIONS":"--require=...","argv0":"..."}}
```

## 포인트

- 고급 랩. 실행 경로로 이어지는 가젯을 찾아야 한다.
