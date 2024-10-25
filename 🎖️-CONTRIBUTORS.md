
## 지민철
### 팀장
▶ CICD
- Github Action을 활용하여 MSA 장점을 살려 각각 독립적으로 수정 배포가 가능하게 설계하였음
- 기본적은 EC2 인스턴스에서 환경 세팅

▶ Kafka 공통모듈 설계
- 전략패턴을 사용하여 DDD원칙을 지켰음
- 공통 모듈로 적용하여 코드의 중복성을 최소화 시켰음

▶ 주문 / 결제 개발
- DDD(도메인 주도 설계) 원칙을 적용하여 주문 도메인을 설계하고, 유지보수성을 높임
- 임의의 PG사를 만들어서 결제의 성공 실패를 확률적으로 만듬

▶ 배송 서버 개발
- DDD(도메인 주도 설계) 원칙을 적용하여 배송 도메인을 설계하고, 유지보수성을 높임
- 시나리오별로 시간대별로 스케줄링을 적용 시킴

▶ 전반적인 Kafka 흐름 설계
- 주문, 상품, 결제, 배송에 이르는 전반적인 Kafka 흐름도를 설계하였음
- Saga pattern으로 설계 하였음

▶ 팀 협업을 위한 Git 전략 설계
- 문서 형식 제공
- Git Project PR, Issue template 제공
- 시나리오 template 제공
- Git Branch 전략 제공
- Commit convension 제공

▶ 일정 관리
- 일정 관리, 멘토님과 스케줄 관리, 팀원 관리
- [GitHubjiminchur - Overview](https://github.com/jiminchur)​

## 한정원
### 부팀장
▶ 설계 & 성장
- 가이드 데이터를 제공
- 팀원이 주도적으로 생각하도록, 수정하고 작성하도록 함
- 팀원이 수정과 리뷰를 통해 교정을 반복해서 팀원의 학습과 성장 유도
- 코드리뷰를 통해 코드 통일성과 개선, 패턴 적용 시킴
- 반박 시 이유와 설명을 해서 팀원을 납득시킴

▶ 시나리오
- 초기에 상품, 주문, 배달 시나리오를 작성할때 팀 원에게 우선 지향하는 시나리오를 설명
- 팀 원이 작성한 시나리오 리뷰를 보고 설득과 이해 시키는 과정을 반복
- 중간에 다르게 이해하고 작업을 하는 경우인 경우에도 다시 제안을 해서 시나리오 변경

▶ API 명세서
- 검색 시 get, post을 어떤 것을 써야 하는지 설명, 가이드
- rest api 규칙에 따라 맨 앞은 콜렉션 명이 들어가야하는지 설명, 설득
    - 버전이 존재해서 맨앞에 콜렉션을 두고 하위로 해당 /companyId={companyId} 로 조회 해아한다
    - 수정시 각각 엔드포인트를 다르게해서 로그로 에러를 찾기 쉽게 한다던지

▶ DB 명세서
- 가이드 테이블을 미리 만들어놓음
    - 왜 컬럼이름을 이렇게 지어야하는지
    - 이 컬럼이 왜 필요한지

▶ DDD Layered Architecture
- 구조를 만들어 놓음
- user서버, hub 서버를 미리 만들어서, 이 형식대로 만들라고 팀원에게 공유함

▶ Multi Module
- 멀티 모듈 카테고리를 INFRA, BOOT, DATA, MONITOR, CLOUD로 크게 카테고리를 나누고 적용하면서, 팀원을 이해시킴
    - DATA: api-data : BOOT에 들어있는 서버들이 공통으로 사용하는 data를 넣어놓음
    - DATA: core-data : 유저서버, 게이트서버에서 사용할, 인증, UserROLE, HeaderConstant 같은, 인증시 필요한 data를 넣어둥, api-data를 사용하자니 api-data는 gateway와 상관없는 데이터가 많아서 분리함
    - INFRA:api-config : BOOT에서 공통으로 사용하는 설정 파일을 넣어둠, 중복 제거(cache, datetime, error, feignclient, mapper, querydsl, securiy, swagger)
    - INFRA:auth-common : jwtUtil, AuthConstants, RedisConstants
    - INFRA:api-communication : Kafaka, feignclient 호출 

▶ Gateway
- reactive 함수로 작성

▶ User
- 스프링시큐리티 공통 CommonApiHeaderFilter 만들어서 각 서버에서 설정을 통일 시킴-
- [GitHubdev-wonny - Overview](https://github.com/dev-wonny)​


## 봉대현
### 팀원

▶ 상품 서비스 개발
- 상품 등록, 수정, 삭제 기능을 구현하여 사용자가 손쉽게 상품 정보를 관리할 수 있도록 지원
- 상품 데이터에 캐싱을 적용하여 조회 성능을 개선
- DDD(도메인 주도 설계) 원칙을 적용하여 상품 도메인을 설계하고, 유지보수성을 높임

▶ 재고 관리 개발
- 재고 수량의 비관적 락을 구현하여 데이터 정합성을 유지하며 동시성 문제를 해결.
- Kafka를 활용한 비동기 메시지 처리로 주문 생성 시 재고 수량 감소 요청을 효과적으로 관리, 성능 향상.
- 재고 변화에 따른 알림 기능을 추가하여 관리자에게 신속한 대응을 가능하게 함.
- kafka의 메시지 오류 및 DLT 구현(오류가 발생한 메시지를 별도의 주제로 저장하여, 오류 원인을 분석하고 재처리)

▶ 재고 기록 관리 개발
- 재고 수량 변동관련 기록들을 관리
- [GitHubbongdaehyun - Overview](https://github.com/bongdaehyun)​


## 이재구
### 팀원
▶ 초입에 개인 사정으로 인해 잠시 쉬셨다가, 다시 참여.
- 테스트 코드 작성
- 최종 발표 브로슈어 작성
- [GitHub dlworn5434 - Overview](https://github.com/dlworn5434)
