# 라우팅 기반 SSRF

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

라우팅 기반 SSRF.

## 풀이

Host를 내부 주소로 바꿔 프론트가 내부로 라우팅하게 한다.

```
Host: 192.168.0.1
```

## 포인트

- Host가 백엔드 라우팅 대상으로 쓰이는 결함.
