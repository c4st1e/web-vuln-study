# 사용자 제공 객체로 정보가 노출되는 서버 측 템플릿 인젝션

- 원문: [Lab](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

사용자 제공 객체로 민감 정보 노출(Django 등).

## 풀이

Django 템플릿. 퍼즈로 엔진을 식별하고 `{% debug %}`로 접근 가능한 객체를 보고 `settings.SECRET_KEY`를 출력한다.

1. 상품 설명 템플릿을 편집해 퍼즈 문자열을 넣어 에러로 Django임을 확인:

```
${{<%[%'"}}%\
```

2. `{% debug %}`를 넣고 저장 → 접근 가능한 객체 목록에 `settings`가 있음을 확인.
3. SECRET_KEY 출력:

```
{{settings.SECRET_KEY}}
```

4. 저장 후 출력된 secret key를 "Submit solution"에 제출.

## 포인트

- 템플릿 엔진 식별 → 내장 디버그 태그로 노출 객체 탐색 → `settings.SECRET_KEY` 정보 노출.
