# dangling markup을 이용한 비밀번호 재설정 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-password-reset-poisoning-via-dangling-markup)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

dangling markup을 이용한 재설정 포이즈닝.

## 풀이

Host/헤더 주입으로 재설정 메일 본문에 dangling markup을 넣어 토큰을 외부로 유출.

## 포인트

- 고급 랩. 메일 템플릿에 마크업이 반영되는 점을 악용.
