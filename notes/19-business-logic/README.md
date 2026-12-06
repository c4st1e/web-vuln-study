# 비즈니스 로직 취약점

- 원문 주제: Business logic vulnerabilities
- 공식 랩 목록: [LABS.md](../../LABS.md#business-logic)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

코드 버그가 아니라 **설계·흐름의 전제가 잘못**돼 생기는 취약점. 개발자가 "사용자는 이렇게만 쓸 것"이라고 가정한 부분을 벗어나면 통제가 무너진다.

예: 음수 수량으로 가격 조작, 클라이언트가 보낸 가격을 신뢰, 단계를 건너뛰어 결제 우회, 극단적 입력(아주 큰 수, 빈 값)에 대한 처리 부재.

## 공격 흐름 / 체크리스트

1. 기능의 **의도된 흐름**과 각 단계의 전제를 파악한다.
2. 클라이언트가 보내는 값 중 서버가 그대로 믿는 것을 찾는다(가격, 수량, 권한).
3. 전제를 깬다: 음수·0·아주 큰 값, 단계 건너뛰기, 순서 바꾸기, 같은 요청 반복.
4. 여러 기능을 조합했을 때 생기는 모순(할인 중첩 등)을 찾는다.
5. 극단적/예외적 입력에 대한 처리 누락을 노린다.

## 자주 쓰는 페이로드

```text
# 클라이언트가 보낸 가격 신뢰
POST /cart   price=0   (또는 음수)

# 수량으로 총액 뒤집기
quantity=-1

# 단계 건너뛰기 (장바구니 확인 없이 결제 확정 직접 호출)
POST /cart/checkout   (중간 검증 단계 생략)

# 큰 수 오버플로/반올림
quantity=99999999999
```

## 방어 방법

- 모든 값을 **서버에서 재검증**한다(가격·권한·재고를 클라이언트에서 받지 않기).
- 다단계 과정의 순서·완료 여부를 서버가 강제한다.
- 입력의 도메인 제약(범위, 부호, 형식)을 명시적으로 검사한다.
- 비정상·예외 입력에 대한 처리를 설계 단계에서 포함한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [클라이언트 측 통제를 과도하게 신뢰함](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls) |[풀이](01-logic-flaws-excessive-trust-in-client-side-controls.md) |
| ⬜ | 🟢 초급 | [고수준(high-level) 로직 취약점](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level) |[풀이](02-logic-flaws-high-level.md) |
| ⬜ | 🟢 초급 | [일관성 없는 보안 통제](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls) |[풀이](03-logic-flaws-inconsistent-security-controls.md) |
| ⬜ | 🟢 초급 | [비즈니스 규칙을 허술하게 적용함](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules) |[풀이](04-logic-flaws-flawed-enforcement-of-business-rules.md) |
| ⬜ | 🟡 중급 | [저수준(low-level) 로직 결함](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-low-level) |[풀이](05-logic-flaws-low-level.md) |
| ⬜ | 🟡 중급 | [예외적인 입력을 일관성 없이 처리함](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input) |[풀이](06-logic-flaws-inconsistent-handling-of-exceptional-input.md) |
| ⬜ | 🟡 중급 | [이중 용도 엔드포인트의 허술한 분리](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-weak-isolation-on-dual-use-endpoint) |[풀이](07-logic-flaws-weak-isolation-on-dual-use-endpoint.md) |
| ⬜ | 🟡 중급 | [불충분한 워크플로 검증](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation) |[풀이](08-logic-flaws-insufficient-workflow-validation.md) |
| ⬜ | 🟡 중급 | [결함 있는 상태 머신을 이용한 인증 우회](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine) |[풀이](09-logic-flaws-authentication-bypass-via-flawed-state-machine.md) |
| ⬜ | 🟡 중급 | [무한으로 돈을 버는 로직 결함](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-infinite-money) |[풀이](10-logic-flaws-infinite-money.md) |
| ⬜ | 🟡 중급 | [암호화 오라클을 이용한 인증 우회](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle) |[풀이](11-logic-flaws-authentication-bypass-via-encryption-oracle.md) |
| ⬜ | 🔴 고급 | [이메일 주소 파싱 차이로 접근 통제 우회하기](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-bypassing-access-controls-using-email-address-parsing-discrepancies) |[풀이](12-logic-flaws-bypassing-access-controls-using-email-address-pa.md) |

## 참고

- [PortSwigger — Business logic vulnerabilities](https://portswigger.net/web-security/logic-flaws)
