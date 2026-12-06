# 웹 캐시 디셉션

- 원문 주제: Web cache deception
- 공식 랩 목록: [LABS.md](../../LABS.md#web-cache-deception)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

웹 캐시 포이즈닝과 반대로, **피해자의 동적·개인 응답이 캐시에 저장**되게 유도해 공격자가 꺼내 보는 공격. 캐시가 "정적 파일처럼 보이는 URL"을 캐시 가능하다고 판단하는 점을 악용한다.

피해자에게 `/
/profile/nonexistent.css` 같은 URL을 열게 하면, 서버는 프로필(개인 정보)을 반환하는데 캐시는 `.css`라서 저장 → 공격자가 같은 URL로 그 응답을 가져온다.

## 공격 흐름 / 체크리스트

1. 개인 정보를 반환하는 인증된 페이지를 찾는다(`/my-account`).
2. 서버와 캐시가 **경로/확장자를 다르게 해석**하는 지점을 찾는다.
   - 경로 매핑(`/account/foo.css`가 `/account`로 처리)
   - 경로 구분자(`;`, `%2f`, `#`, 개행)
   - 오리진/캐시 정규화 차이
3. 정적처럼 보이는 URL로 개인 응답이 **캐시되는지** 확인한다(`X-Cache`).
4. 피해자가 그 URL을 열게 한 뒤, 공격자가 같은 URL로 캐시된 응답을 가져온다.

## 자주 쓰는 페이로드

```text
# 경로 매핑 (존재하지 않는 정적 세그먼트 덧붙이기)
/my-account/wcd.css
/my-account/nonexistent.js

# 경로 구분자 / 정규화 차이
/my-account;foo.css
/my-account%23foo.css
/my-account%2ffoo.css
/my-account%0afoo.css

# 확인
GET /my-account/wcd.css  →  응답에 개인 정보 + X-Cache: hit
```

## 방어 방법

- 캐시가 **응답의 Cache-Control/Content-Type**을 따르게 하고, 확장자만으로 캐시하지 않는다.
- 서버와 캐시의 경로 정규화를 일치시킨다.
- 개인·인증 응답에 `Cache-Control: no-store`를 명시한다.
- 정적 자원은 별도 경로/도메인으로 분리한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [경로 매핑을 이용한 웹 캐시 디셉션](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-mapping) |[풀이](01-wcd-exploiting-path-mapping.md) |
| ⬜ | 🟡 중급 | [경로 구분자를 이용한 웹 캐시 디셉션](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters) |[풀이](02-wcd-exploiting-path-delimiters.md) |
| ⬜ | 🟡 중급 | [오리진 서버 정규화를 이용한 웹 캐시 디셉션](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-origin-server-normalization) |[풀이](03-wcd-exploiting-origin-server-normalization.md) |
| ⬜ | 🟡 중급 | [캐시 서버 정규화를 이용한 웹 캐시 디셉션](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-cache-server-normalization) |[풀이](04-wcd-exploiting-cache-server-normalization.md) |
| ⬜ | 🔴 고급 | [정확히 일치하는 캐시 규칙을 이용한 웹 캐시 디셉션](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-exact-match-cache-rules) |[풀이](05-wcd-exploiting-exact-match-cache-rules.md) |

## 참고

- [PortSwigger — Web cache deception](https://portswigger.net/web-security/web-cache-deception)
