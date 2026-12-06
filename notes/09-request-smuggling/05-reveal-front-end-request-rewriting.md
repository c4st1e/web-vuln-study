# HTTP 요청 스머글링으로 프론트엔드의 요청 재작성 내용 알아내기

- 원문: [Lab](https://portswigger.net/web-security/request-smuggling/exploiting/lab-reveal-front-end-request-rewriting)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

프론트엔드가 요청을 어떻게 재작성하는지(추가 헤더) 알아낸다.

## 풀이

숨긴 요청의 본문 파라미터로 다음 요청을 흘려 넣어, 프론트가 붙인 헤더가 응답에 반사되게 한다.

```
0

POST /search HTTP/1.1
Content-Length: 200
...
search=
```

## 포인트

- 반사된 검색 결과에 프론트가 추가한 헤더(예: X-...-IP)가 드러난다.
