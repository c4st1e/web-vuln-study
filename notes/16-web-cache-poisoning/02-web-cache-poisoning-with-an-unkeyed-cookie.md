# 캐시 키에 없는 쿠키를 이용한 웹 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-cookie)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

캐시 키에 없는 쿠키로 오염.

## 풀이

특정 쿠키가 응답에 반영되고 키에 없으면, 그 쿠키 값에 payload를 넣어 캐시에 심는다.

## 포인트

- 쿠키가 unkeyed인 경우.
