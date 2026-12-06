# 일부 SVG 마크업이 허용된 Reflected XSS

- 원문: [Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed)
- 난이도: 🟡 중급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

일부 SVG 마크업만 허용. 허용된 SVG 요소/이벤트로 실행.

## 풀이

1. Intruder로 허용 SVG 태그·속성 탐색.
2. 보통 다음이 통한다:

```
<svg><animatetransform onbegin=alert(1)>
```

## 포인트

- SVG의 애니메이션 요소는 `onbegin` 등 이벤트를 가진다.
