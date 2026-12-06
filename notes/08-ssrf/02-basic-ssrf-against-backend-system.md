# 다른 백엔드 시스템을 대상으로 한 기본 SSRF

- 원문: [Lab](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

다른 백엔드 시스템(내부 IP)의 관리자 기능 접근.

## 풀이

내부 대역을 스캔해 admin을 찾고 사용자 삭제.

```
stockApi=http://192.168.0.1:8080/admin
```

(마지막 옥텟을 Intruder로 1~255 스캔)

## 포인트

- 내부 IP 대역 스캔이 핵심.
