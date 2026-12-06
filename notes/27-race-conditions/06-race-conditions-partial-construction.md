# 부분 생성(partial construction) 경쟁 상태

- 원문: [Lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

부분 생성(partial construction) 경쟁 상태.

## 풀이

사용자 생성 중 토큰이 DB에 저장되기 전 짧은 창에서, `null`/빈 배열이 유효 토큰으로 매칭되는 부분 생성(partial construction) 상태를 노린다.

1. 등록은 `@ginandjuice.shop`만 가능하고 확인 링크가 필요한데 그 메일함에 접근 불가함을 확인한다.
2. `/resources/static/users.js`에서 확인이 `POST /confirm?token=...`로 이뤄짐을 알아낸다.
3. 토큰 파라미터 실험:
   - 임의 값 → `Incorrect token`
   - 제거 → `Missing parameter`
   - 빈 값 → `Forbidden`(빈 문자열 패치됨)
   - 빈 배열 → `Invalid token: Array`

```
POST /confirm?token[]=
```

4. 등록 요청(`POST /register`)과, 빈 배열 토큰의 확인 요청(`POST /confirm?token[]=`)을 Turbo Intruder single-packet으로 **동시** 다수 전송한다.
5. 토큰이 아직 저장되지 않은(=null 상당) 순간에 빈 배열이 매칭되어 계정이 확인된다. 그 계정으로 로그인한다.

## 포인트

- 객체(사용자)가 부분적으로만 생성된 사이 상태에서 토큰 필드가 미초기화(null)일 때, `token[]=`(빈 배열)이 그 값과 일치해 통과.
- single-packet으로 레이스 창을 넓게 공략.
