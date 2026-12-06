# Java 역직렬화용 커스텀 가젯 체인 만들기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

Java 역직렬화용 커스텀 가젯 체인을 직접 제작.

## 풀이

노출된 소스(`/backup/`)를 읽어 커스텀 가젯을 만든다. `ProductTemplate.readObject()`가 `id`를 SQL에 그대로 넣는다.

1. 로그인 후 세션 쿠키가 직렬화 Java 객체임을 확인한다.
2. 사이트맵에서 `/backup/AccessTokenUser.java`가 열리는 것을 보고, `/backup/` 디렉터리에서 `ProductTemplate.java`도 얻는다.
3. `ProductTemplate.readObject()`가 `id` 속성을 SQL 문에 넣는 것을 확인(SQL 인젝션 가젯).
4. 누출된 소스대로, `id`에 임의 SQL(예: 관리자 비밀번호 추출용 UNION/서브쿼리)을 넣은 `ProductTemplate`을 생성·직렬화·Base64 인코딩하는 작은 Java 프로그램을 작성한다(PortSwigger 제공 템플릿의 `your-payload-here`만 교체 가능).
5. 생성한 Base64 객체를 세션 쿠키로 보내 SQL 인젝션 결과(관리자 비밀번호)를 얻어 로그인/삭제.

## 포인트

- 역직렬화 진입점(`readObject`)이 신뢰 없이 SQL에 값을 넘기면, 직접 만든 가젯 객체로 SQLi를 발사할 수 있다.
- 소스 노출(`/backup`)이 커스텀 체인 작성의 열쇠.
