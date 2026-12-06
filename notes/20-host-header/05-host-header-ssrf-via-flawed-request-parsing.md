# 결함 있는 요청 파싱을 이용한 SSRF

- 원문: [Lab](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

결함 있는 요청 파싱으로 SSRF.

## 풀이

Host 헤더 수정은 차단되지만, **요청선에 절대 URL**을 넣으면 그쪽이 검증되고 Host 헤더는 SSRF에 쓰인다.

1. Host를 바꾸면 차단됨을 확인. 대신 요청선을 절대 URL로:

```
GET https://YOUR-LAB-ID.web-security-academy.net/ HTTP/1.1
```

이때는 Host를 바꿔도 차단되지 않고 타임아웃 → 절대 URL이 검증 대상.
2. Host를 Collaborator로 바꿔 전송 → 상호작용 수신(SSRF 확인):

```
GET https://YOUR-LAB-ID.web-security-academy.net/ HTTP/1.1
Host: BURP-COLLABORATOR-SUBDOMAIN
```

3. Intruder로 "Update Host header" 끄고 Host로 `192.168.0.0/24`를 스캔해 관리자 인터페이스 IP를 찾는다.
4. Repeater에서 요청선 절대 URL에 `/admin`을 붙여 접근하고 carlos를 삭제한다.

## 포인트

- 파싱 불일치: 검증기는 요청선 절대 URL을, 백엔드 라우팅은 Host를 사용 → Host로 내부 SSRF.
