## [init] grafana monitoring setting for server's healthy check from prometheus and application's logs from loki

1. 로그 확인 환경 설정 과정
  * [Prometheus 프로젝트에 적용](https://cutewonny.tistory.com/entry/prometheus)   
  * [Grafana 프로젝트에 적용](https://cutewonny.tistory.com/entry/Grafana)   
  * [Grafana와 slack 연동](https://cutewonny.tistory.com/entry/grafana-slack-%EC%97%B0%EB%8F%99)   
  * [Grafana에 loki 추가](https://cutewonny.tistory.com/entry/loki-grafana)   

2. 결과
    - 로그 확인 환경을 세팅
    - 그라파나에서 한 번에 확인 가능😎
      - 모든 서버들의 상태
      - application에서 발생하는 로그들

 3. 이유
    - 지난번 프로젝트에서 aws에 배포했는데, 로그를 못 보니 답답했음.


[#14 issue](https://github.com/dev-wonny/coopang/issues/14)