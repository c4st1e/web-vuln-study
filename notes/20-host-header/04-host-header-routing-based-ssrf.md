# 라우팅 기반 SSRF

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

라우팅 기반 SSRF.

## 풀이

프런트엔드가 Host 헤더로 백엔드 라우팅을 결정해 라우팅 기반 SSRF가 된다.

1. `GET /`의 Host 값을 Collaborator 페이로드로 바꿔 전송 → Collaborator에 HTTP 상호작용이 오면 임의 서버로 요청을 보낼 수 있음(SSRF) 확인.
2. `GET /`를 Intruder로 보내 "Update Host header to match target"을 끄고, Host를 내부 IP 대역으로 스캔:

```
Host: 192.168.0.§0§
```

Numbers 페이로드 0–255로 공격.
3. 결과를 Status로 정렬 → 한 요청만 `/admin`으로 302 리다이렉트되는 IP를 찾는다.
4. 그 요청을 Repeater로 보내 요청선을 `GET /admin`으로 바꿔 관리자 패널에 접근하고, 삭제 폼으로 carlos를 삭제한다.

## 포인트

- Host 헤더가 내부 라우팅 목적지를 정하면, 내부 IP를 넣어 관리자 전용 백엔드에 도달(SSRF)한다.
