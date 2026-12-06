# 로그인 유지(stay-logged-in) 쿠키 무차별 대입하기

- 원문: [Lab](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

'로그인 유지' 쿠키를 무차별 대입.

## 풀이

쿠키가 `base64(username:md5(password))` 구조. 오프라인으로 비밀번호 후보의 해시를 만들어 맞춘다.

## 포인트

- 쿠키 구조를 역설계해 예측.
