# 연결 상태 공격으로 Host 검증 우회하기

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-host-validation-bypass-via-connection-state-attack)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

연결 상태 공격으로 Host 검증 우회.

## 풀이

첫 요청의 Host만 검증하고 같은 커넥션의 후속 요청은 재검증하지 않는(connection state) 허점을 노린다.

1. `GET /`를 Repeater로 보내 경로를 `/admin`, Host를 `192.168.0.1`로 바꿔 보낸다 → 홈으로 리다이렉트(직접은 막힘).
2. 탭을 복제해 둘을 한 그룹에 넣는다. 첫 탭은 경로 `/`, Host를 정상 랩 호스트로 되돌린다.
3. Send mode를 "Send group in sequence (single connection)"로, `Connection: keep-alive`로 설정.
4. 순차 전송 → 두 번째 요청(`/admin`, Host 192.168.0.1)이 관리자 패널 접근 성공.
5. 응답의 삭제 폼에서 action(`/admin/delete`), input(`username`), CSRF 토큰을 확인하고, 두 번째 탭에서 carlos 삭제 요청을 같은 방식으로 보낸다.

## 포인트

- 커넥션 첫 요청만 Host를 검증 → 같은 커넥션의 후속 요청에 내부 Host(192.168.0.1)를 넣어 접근 통제 우회.
