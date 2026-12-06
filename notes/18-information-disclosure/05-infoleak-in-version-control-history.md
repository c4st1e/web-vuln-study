# 버전 관리 기록을 통한 정보 노출

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

버전 관리(.git) 노출로 비밀을 얻는다.

## 풀이

```
/.git/
```

전체를 덤프해 커밋 기록에서 하드코딩된 비밀/비밀번호를 찾는다.

## 포인트

- `.git` 디렉터리 노출은 소스 전체 복원으로 이어진다.
