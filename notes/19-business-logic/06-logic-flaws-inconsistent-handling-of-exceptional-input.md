# 예외적인 입력을 일관성 없이 처리함

- 원문: [Lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

예외적 입력을 일관성 없이 처리.

## 풀이

`/admin`은 `DontWannaCry` 직원(=회사 이메일 도메인)만 접근 가능. 등록 시 이메일 길이 제한으로 도메인이 잘리는 불일치를 노린다.

1. Discover content로 `/admin` 경로를 찾고, 접근 시 "DontWannaCry 사용자만 가능" 메시지와 등록 페이지의 회사 이메일 안내를 확인한다.
2. 이메일 클라이언트에서 내 서브도메인 `@YOUR-EMAIL-ID.web-security-academy.net`을 확인한다.
3. 로컬파트를 아주 길게(200자+) 만들어, 전체 길이가 잘리는 지점에 `@dontwannacry.com`을 끼운 형태로 등록한다:

```
very-long-string...@dontwannacry.com.YOUR-EMAIL-ID.web-security-academy.net
```

(서버가 길이 제한으로 도메인을 자르면 `@dontwannacry.com`만 남아 유효 직원으로 인식되지만, 실제 확인 메일은 내 메일서버로 도착하도록 구성)
4. 확인 메일로 계정을 활성화하고 `/admin`에 접근해 carlos를 삭제한다.

## 포인트

- 입력 길이 처리의 불일치(저장은 자르고, 메일 전송은 전체 사용)로 도메인 검증을 우회.
