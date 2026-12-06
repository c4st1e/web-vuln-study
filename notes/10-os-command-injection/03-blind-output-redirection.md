# 출력 리다이렉션을 이용한 Blind OS 명령어 인젝션

- 원문: [Lab](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

출력을 웹에서 접근 가능한 파일로 리다이렉트해 읽는다.

## 풀이

```
& whoami > /var/www/images/output.txt &
```

그 뒤 이미지 로드 파라미터로 `output.txt`를 요청해 내용 확인.

## 포인트

- 쓰기 가능한 웹 루트 경로가 필요.
