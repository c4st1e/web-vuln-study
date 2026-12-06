# 샌드박스 환경의 서버 측 템플릿 인젝션

- 원문: [Lab](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

샌드박스 환경의 SSTI를 탈출.

## 풀이

허용된 객체에서 클래스 로더/리플렉션을 타고 샌드박스를 벗어난다(Freemarker `new()` 제한 우회 등).

## 포인트

- 고급 랩. 허용된 빌트인과 우회 벡터를 엔진 문서/치트시트로 찾아야 한다.
