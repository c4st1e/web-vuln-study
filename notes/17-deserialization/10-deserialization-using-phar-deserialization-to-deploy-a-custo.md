# PHAR 역직렬화로 커스텀 가젯 체인 실행하기

- 원문: [Lab](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-phar-deserialization-to-deploy-a-custom-gadget-chain)
- 난이도: 🔴 고급

> 실제 라이브 인스턴스에서 직접 푼 기록이 아니라, 랩의 동작 방식을 바탕으로 정리한 풀이입니다.
> 테이블·컬럼명, 컬럼 수, 차단 목록 등 구체적인 값은 인스턴스마다 다를 수 있으니 직접 확인하며 맞추세요.

## 목표

PHAR 역직렬화로 가젯 체인 실행.

## 풀이

메타데이터에 직렬화 객체를 담은 PHAR을 만들어 이미지로 업로드, 파일 작업 함수가 `phar://`로 접근하게 유도.

## 포인트

- 고급 랩. 파일 작업 함수가 phar 스트림을 역직렬화하는 점을 악용.
