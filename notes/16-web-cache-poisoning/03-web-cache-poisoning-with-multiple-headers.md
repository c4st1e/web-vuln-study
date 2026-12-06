# 여러 헤더를 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

여러 헤더를 조합해 오염.

## 풀이

```
X-Forwarded-Host: COLLABORATOR
X-Forwarded-Scheme: nothttps
```

스킴/호스트 조합으로 공격자 자원을 로드하도록 유도.

## 포인트

- 단일 헤더로 부족할 때 조합.
