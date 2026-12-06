# 정보 노출

- 원문 주제: Information disclosure
- 공식 랩 목록: [LABS.md](../../LABS.md#information-disclosure)

> 강의 내용을 옮기지 말고, 이해한 내용을 내 말로 정리하세요.
>
> 아래 내용은 직접 정리한 초안입니다. 랩을 풀면서 고치고 덧붙이세요.

## 핵심 개념

의도치 않게 **민감한 정보가 새어 나가는** 취약점. 그 자체로 피해가 되거나, 다른 공격의 발판이 된다.

흔한 출처: 상세 에러 메시지, 디버그/상태 페이지, 백업 파일(`.bak`, `~`), 노출된 `.git`, `robots.txt`·주석 속 힌트, TRACE 등.

## 공격 흐름 / 체크리스트

1. 비정상 입력을 넣어 에러 메시지에 스택트레이스·버전·경로가 노출되는지 본다.
2. 디버그/상태 페이지(`/debug`, `/status`, phpinfo 등)를 찾는다.
3. 백업·임시 파일을 추측한다(`file.php~`, `file.php.bak`, `.old`).
4. 버전 관리 노출을 확인한다(`/.git/`, `/.svn/`).
5. `robots.txt`, HTML 주석, JS 파일에서 숨은 경로·키를 찾는다.
6. 콘텐츠 디스커버리 도구로 비공개 경로를 탐색한다.

## 자주 쓰는 페이로드

```text
# 에러 유발
?productId=example   (숫자 기대 자리에 문자)

# 흔한 노출 경로
/robots.txt   /sitemap.xml   /.git/config   /backup/
/file.php.bak   /file.php~   /.env

# .git 노출 시 전체 복원
git-dumper http://VICTIM/.git/ ./out

# 디버그 토글
?debug=true   /phpinfo.php
```

## 방어 방법

- 운영 환경에서 상세 에러·디버그 출력을 끄고, 일반화된 에러만 보여 준다.
- 백업·임시·VCS 디렉터리를 웹 루트에서 제거한다.
- 응답 헤더·주석에서 버전·내부 정보를 뺀다.
- 비공개 경로도 추측 불가가 아니라 인가로 보호한다.

## 랩 풀이

풀이 노트는 이 폴더에 [템플릿](../_TEMPLATE.md)을 복사해서 만들고, 아래 '노트' 칸에 링크하세요.

| 상태 | 난이도 | 랩 | 노트 |
|:---:|---|---|---|
| ⬜ | 🟢 초급 | [에러 메시지를 통한 정보 노출](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages) |[풀이](01-infoleak-in-error-messages.md) |
| ⬜ | 🟢 초급 | [디버그 페이지를 통한 정보 노출](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page) |[풀이](02-infoleak-on-debug-page.md) |
| ⬜ | 🟢 초급 | [백업 파일을 통한 소스 코드 노출](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files) |[풀이](03-infoleak-via-backup-files.md) |
| ⬜ | 🟢 초급 | [정보 노출을 이용한 인증 우회](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass) |[풀이](04-infoleak-authentication-bypass.md) |
| ⬜ | 🟡 중급 | [버전 관리 기록을 통한 정보 노출](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history) |[풀이](05-infoleak-in-version-control-history.md) |

## 참고

- [PortSwigger — Information disclosure](https://portswigger.net/web-security/information-disclosure)
