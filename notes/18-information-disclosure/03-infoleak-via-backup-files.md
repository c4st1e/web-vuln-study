# 백업 파일을 통한 소스 코드 노출

- 원문: [Lab](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files)
- 난이도: 🟢 초급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

백업 파일에서 소스 코드를 얻어 비밀을 추출.

## 풀이

```
/backup/ProductTemplate.java.bak
```

소스에서 DB 비밀번호 등을 찾아 사용.

## 포인트

- `~`,`.bak`,`.old` 등 백업 확장자를 시도.
