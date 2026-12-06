# dangling markup을 이용한 비밀번호 재설정 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-password-reset-poisoning-via-dangling-markup)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

dangling markup을 이용한 재설정 포이즈닝.

## 풀이

비밀번호 재설정 메일 본문에 새 비밀번호가 직접 들어가고, raw HTML 보기는 sanitize되지 않는다. Host 헤더에 임의 포트로 dangling markup을 심어 메일 본문을 유출한다.

1. 내 계정 비밀번호 재설정을 요청하고, 메일 본문에 토큰 없이 새 비밀번호가 직접 담김을 확인한다.
2. 렌더링 뷰는 DOMPurify로 정화되지만 "raw HTML 보기"는 정화되지 않음을 확인한다.
3. `POST /forgot-password`에서 Host의 도메인은 못 바꾸지만 임의 비숫자 포트는 붙여도 도달함을 확인:

```
Host: YOUR-LAB-ID.web-security-academy.net:arbitraryport
```

4. 포트 자리에 dangling markup(닫히지 않은 속성/태그)을 넣어, 메일 본문의 비밀번호가 내 익스플로잇 서버로 전송되게 한다. carlos 대상으로 재설정을 트리거한다.
5. 유출된 비밀번호로 carlos 로그인.

## 포인트

- Host 헤더가 메일 내 링크/마크업에 반영되고 raw 뷰가 정화되지 않으면, dangling markup으로 본문(새 비밀번호)을 외부로 샐 수 있다.
