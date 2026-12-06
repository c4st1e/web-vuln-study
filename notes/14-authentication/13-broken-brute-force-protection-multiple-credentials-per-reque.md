# 허술한 무차별 대입 방어: 요청 하나에 여러 자격 증명

- 원문: [Lab](https://portswigger.net/web-security/authentication/password-based/lab-broken-brute-force-protection-multiple-credentials-per-request)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

요청 하나에 여러 자격 증명을 보내 대입 방어 우회.

## 풀이

JSON 비밀번호 필드를 배열로 보낸다.

```
{"username":"carlos","password":["000000","000001",...]}
```

## 포인트

- 고급 랩. 서버가 배열을 순회 검증하는 결함.
