# 에러 메시지를 통한 정보 노출

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

에러 메시지에서 민감 정보(스택트레이스, 버전 등)를 얻는다.

## 풀이

숫자를 기대하는 파라미터에 문자를 넣어 예외를 유발.

```
?productId=example
```

스택트레이스에서 프레임워크/버전을 확인.

## 포인트

- 운영에서 상세 에러를 노출하면 공격 단서가 된다.
