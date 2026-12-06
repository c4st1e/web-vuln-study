# 요청 파라미터로 제어되는 사용자 ID (예측 불가능한 ID)

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

예측 불가능한 ID(GUID)지만 다른 곳에서 노출됨.

## 풀이

블로그 글 작성자 링크 등에서 carlos의 GUID를 얻어:

```
/my-account?id=<carlos-GUID>
```

## 포인트

- GUID가 다른 기능에서 새는지 확인.
