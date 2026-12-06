# 내부 캐시 포이즈닝

- 원문: [Lab](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-internal)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

내부 캐시 오염.

## 풀이

외부 캐시와 내부 캐시 2단 구조. 내부 캐시가 쿼리스트링을 unkeyed로 처리해, cache-buster를 붙여도 내부 캐시 조각이 오염된 채 남는다.

1. 홈 `GET /`가 오라클. 쿼리 변경이 항상 반영 → 외부 캐시는 쿼리를 키에 포함. Param Miner로 동적 cache-buster 추가해 외부 캐시 우회.
2. `X-Forwarded-Host`에 익스플로잇 서버 URL을 넣어 전송. 운이 맞으면 canonical·analytics.js·geolocate.js가 모두 내 URL로 바뀌지만, 보통은 geolocate.js만 그대로 남는다.
3. 반복 전송하면 geolocate.js 조각도 내 URL로 덮인다 → 이 조각은 **내부 캐시**가 별도 저장(쿼리 unkeyed).
4. `X-Forwarded-Host`를 제거하고 재전송해도 내부 캐시된 조각이 여전히 공격자 URL을 반영 → 정식 트래픽에 전파.

## 포인트

- 다단 캐시에서 내부 캐시의 unkeyed 쿼리를 이용하면, cache-buster로 외부 캐시를 우회하면서도 내부 캐시 조각을 영구 오염시킬 수 있다.
