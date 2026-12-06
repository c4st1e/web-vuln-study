# 안전하지 않은 직접 객체 참조(IDOR)

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

안전하지 않은 직접 객체 참조(IDOR)로 남의 파일 접근.

## 풀이

```
/download-transcript/1.txt → /download-transcript/2.txt
```

## 포인트

- 예측 가능한 식별자로 타인 자원 접근.
