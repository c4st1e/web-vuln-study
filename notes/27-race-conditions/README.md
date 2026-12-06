# 경쟁 상태 (Race condition)

- 원문 주제: Race conditions
- 공식 랩 목록: [LABS.md](../../LABS.md#race-conditions)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

여러 요청이 **거의 동시에** 처리되면서, 검사와 사용 사이의 짧은 시간차(TOCTOU)를 노려 통제를 깨는 취약점. 예: 쿠폰·기프트카드 중복 사용, 잔액 초과 인출, 한도 초과.

핵심은 "검사 → 반영" 사이의 윈도를 같은 시점의 병렬 요청으로 파고드는 것. HTTP/2의 single-packet attack(또는 last-byte sync)으로 요청들을 동시에 도달시킨다.

## 공격 흐름 / 체크리스트

1. "한 번만 허용" 성격의 동작을 찾는다(쿠폰 적용, 인출, 투표 등).
2. 그 요청을 **여러 개 동시에** 보내 중복 반영되는지 본다.
3. Burp Repeater의 그룹 전송(parallel / single-packet)으로 동시성을 만든다.
4. 여러 엔드포인트가 공유 상태를 건드리면, 그들을 섞어 순서 의존 결함을 노린다.
5. 부분 생성(객체가 완전히 만들어지기 전 상태)을 노리는 변종도 시험한다.

## 자주 쓰는 페이로드

```text
# Burp Repeater
- 요청들을 탭 그룹으로 묶기
- "Send group in parallel (single-packet attack)" 선택
- 동일 요청 N개 (예: 쿠폰 적용 20회)

# 개념 (의사코드)
balance=검사(>=amount)   ← 여러 요청이 동시에 이 시점을 통과
balance-=amount          ← 각자 차감 → 잔액보다 많이 인출
```

## 방어 방법

- 공유 자원 갱신을 **원자적**으로 처리한다(DB 트랜잭션, `SELECT ... FOR UPDATE`, 고유 제약).
- "한 번만" 동작은 멱등 키·락으로 중복을 막는다.
- 검사와 반영을 하나의 원자적 연산으로 묶는다(check-then-act 분리 금지).

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [한도 초과(limit overrun) 경쟁 상태](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun) |[풀이](01-race-conditions-limit-overrun.md) |
| ⬜ | 🟡 중급 | [경쟁 상태로 요청 횟수 제한 우회하기](https://portswigger.net/web-security/race-conditions/lab-race-conditions-bypassing-rate-limits) |[풀이](02-race-conditions-bypassing-rate-limits.md) |
| ⬜ | 🟡 중급 | [여러 엔드포인트에 걸친 경쟁 상태](https://portswigger.net/web-security/race-conditions/lab-race-conditions-multi-endpoint) |[풀이](03-race-conditions-multi-endpoint.md) |
| ⬜ | 🟡 중급 | [단일 엔드포인트 경쟁 상태](https://portswigger.net/web-security/race-conditions/lab-race-conditions-single-endpoint) |[풀이](04-race-conditions-single-endpoint.md) |
| ⬜ | 🟡 중급 | [시간에 민감한 취약점 공격하기](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities) |[풀이](05-race-conditions-exploiting-time-sensitive-vulnerabilities.md) |
| ⬜ | 🔴 고급 | [부분 생성(partial construction) 경쟁 상태](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction) |[풀이](06-race-conditions-partial-construction.md) |

## 참고

- [PortSwigger — Race conditions](https://portswigger.net/web-security/race-conditions)
