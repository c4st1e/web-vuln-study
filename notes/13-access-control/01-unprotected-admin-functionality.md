# 보호되지 않은 관리자 기능

- 원문: [Lab](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

보호되지 않은 관리자 패널로 사용자 삭제.

## 풀이

1. 랩 URL 뒤에 `/robots.txt`를 붙여 연다. `Disallow` 줄이 관리자 패널 경로를 노출한다.

```
/robots.txt
→ Disallow: /administrator-panel
```

2. `/administrator-panel`로 접속한다.
3. carlos를 삭제한다.

## 포인트

- 관리자 기능에 접근 통제가 전혀 없고, 경로만 `robots.txt`로 드러나 있어 그대로 접근 가능.
