# 필수 스킬

- 원문 주제: Essential skills
- 공식 랩 목록: [LABS.md](../../LABS.md#essential-skills)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

개별 취약점이 아니라, 취약점을 **빠르게 찾고 확장**하는 방법론 묶음. PortSwigger는 Burp Scanner의 효율적 활용과 비표준 데이터 구조 다루기를 다룬다.

- 표적 스캔: 전체를 훑지 말고 의심 지점만 골라 스캔해 시간을 아낀다.
- 비표준 구조 스캔: JSON/XML 중첩, Base64, 직렬화 등 Burp가 기본으로 파싱 못 하는 입력을 수동으로 펼쳐 스캔·퍼징한다.

## 공격 흐름 / 체크리스트

1. 애플리케이션을 매핑하고 의심 파라미터·엔드포인트를 추린다.
2. 전체 자동 스캔 대신 선택한 요청/인서션 포인트만 스캔한다.
3. 비표준 입력은 디코드·평탄화해 안쪽 값을 노출시킨다.
4. 펼친 각 필드를 인서션 포인트로 지정해 스캔/퍼징한다.
5. 스캐너 결과를 수동으로 검증한다.

## 자주 쓰는 페이로드

```text
# 중첩 구조를 인서션 포인트로 (예: Base64 안의 JSON)
원본:   data=eyJpZCI6IjEifQ==
디코드: {"id":"1"}
퍼징:   {"id":"1'"}  →  다시 Base64로 감싸 전송

# Burp에서
- 요청 우클릭 → Scan → 특정 인서션 포인트 지정
- Burp 확장: 자동 디코드/재인코딩(Hackvertor), Param Miner
```

## 방어 방법

(방법론 주제라 별도 방어는 없음. 각 취약점 노트의 방어를 참고.)

- 비표준 입력도 역직렬화·디코드 후 **동일하게 검증**한다는 점이 핵심 교훈.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟡 중급 | [표적 스캔으로 취약점 빠르게 찾기](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning) |[풀이](01-discovering-vulnerabilities-quickly-with-targeted-scanning.md) |
| ⬜ | 🟡 중급 | [비표준 데이터 구조 스캔하기](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-scanning-non-standard-data-structures) |[풀이](02-scanning-non-standard-data-structures.md) |

## 참고

- [PortSwigger — Essential skills](https://portswigger.net/web-security/essential-skills)
