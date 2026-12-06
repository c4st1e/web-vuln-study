# 서버 측 프로토타입 오염으로 민감한 데이터 유출하기

- 원문: [Lab](https://portswigger.net/web-security/prototype-pollution/server-side/lab-exfiltrating-sensitive-data-via-server-side-prototype-pollution)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

서버 측 오염으로 민감 데이터 유출.

## 풀이

응답/템플릿 옵션을 오염시켜 데이터가 외부로 나가게 한다.

## 포인트

- 고급 랩. 오염 대상 속성과 유출 채널을 연결.
