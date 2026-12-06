# 샌드박스 환경의 서버 측 템플릿 인젝션

- 원문: [Lab](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

샌드박스 환경의 SSTI를 탈출.

## 풀이

FreeMarker 샌드박스 환경. `product` 객체에서 `getClass()`로 시작해 Object/Class 메서드 체인을 타고 파일 읽기 API에 도달한다.

1. 로그인 후 상품 설명 템플릿을 편집한다. `product` 객체 접근 가능.
2. `${object.getClass()}`가 실행되는지 확인한 뒤, 정적 메서드로 파일을 읽는 체인을 조립한다:

```
${product.getClass().getProtectionDomain().getCodeSource().getLocation().toURI().resolve('/home/carlos/my_password.txt').toURL().openStream().readAllBytes()?join(" ")}
```

3. 저장하면 파일 내용이 10진수 ASCII 코드포인트 열로 출력된다.
4. 그 바이트들을 ASCII로 변환해 비밀번호 문자열을 얻고 "Submit solution"에 제출한다.

## 포인트

- 샌드박스라도 `getClass().getProtectionDomain()...` 체인으로 신뢰 클래스의 정적 메서드에 도달하면 파일 읽기가 가능.
- 출력이 바이트 배열이면 ASCII로 디코딩해 복원.
