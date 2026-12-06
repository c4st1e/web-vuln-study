# DOM 속성을 clobbering해서 HTML 필터 우회하기

- 원문: [Lab](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

HTML 필터(DOMPurify 등)를 DOM 속성 clobbering으로 우회해 XSS.

## 풀이

form/속성 clobbering으로 새니타이저가 참조하는 속성을 덮어쓴다.

## 포인트

- 고급 랩. 사용 중인 필터와 clobbering 대상 속성을 소스에서 파악해야 한다.
