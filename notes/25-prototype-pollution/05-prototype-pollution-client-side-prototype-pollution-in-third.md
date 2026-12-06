# 서드파티 라이브러리의 클라이언트 측 프로토타입 오염

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서드파티 라이브러리를 통한 클라이언트 측 오염.

## 풀이

DOM Invader로 서드파티 라이브러리의 프로토타입 폴루션 → 가젯(`hitCallback` → `setTimeout`)을 자동 발견·익스플로잇한다.

1. Burp 내장 브라우저에서 랩을 열고 DOM Invader + prototype pollution 옵션을 켠다.
2. DevTools의 DOM Invader 탭에서 새로고침 → `hash`(URL 프래그먼트)에서 폴루션 벡터 2개 탐지.
3. "Scan for gadgets" → 스캔 완료 후 `setTimeout()` 싱크에 `hitCallback` 가젯으로 도달함을 확인. "Exploit"으로 PoC(`alert(1)`) 자동 생성됨을 본다.
4. DOM Invader를 끄고, 익스플로잇 서버 body에 피해자를 악성 URL로 이동시키는 스크립트를 만든다:

```html
<script>
location="https://YOUR-LAB-ID.web-security-academy.net/#__proto__[hitCallback]=alert%28document.cookie%29"
</script>
```

5. 본인에게 테스트해 `alert(document.cookie)`가 뜨면 피해자에게 전달한다.

## 포인트

- 서드파티 라이브러리의 콜백 옵션(`hitCallback`)이 가젯이 되어 `setTimeout`으로 흘러 XSS.
- DOM Invader가 소스·가젯 탐색을 자동화해준다.
