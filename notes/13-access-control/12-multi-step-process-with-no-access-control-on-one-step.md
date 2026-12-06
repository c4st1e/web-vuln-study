# 한 단계에만 접근 통제가 없는 다단계 프로세스

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

다단계 과정 중 한 단계에 통제 누락.

## 풀이

관리자만 가능한 동작의 '최종 확정' 요청을 저권한 사용자가 직접 전송.

```
POST /admin-roles  (중간 검증 단계 생략)
```

## 포인트

- 중간 단계만 보호하고 마지막 단계는 비보호.
