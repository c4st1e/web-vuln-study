# 사용자 제공 객체로 정보가 노출되는 서버 측 템플릿 인젝션

- 원문: [Lab](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

사용자 제공 객체로 민감 정보 노출(Django 등).

## 풀이

```
{{settings.SECRET_KEY}}
```

## 포인트

- RCE가 막혀도 노출된 객체 속성으로 비밀값을 읽는다.
