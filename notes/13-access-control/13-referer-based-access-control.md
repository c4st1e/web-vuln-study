# Referer 기반 접근 통제

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-referer-based-access-control)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Referer 기반 접근 통제를 우회.

## 풀이

관리자 하위 동작이 Referer만 검사하면 위조한다.

```
GET /admin/delete?username=carlos
Referer: https://VICTIM/admin
```

## 포인트

- Referer는 신뢰 불가. 위조로 통과.
