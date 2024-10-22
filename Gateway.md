# 시나리오 로직

`1. JWT 검증이 필요 없는 URL 체크`

`2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청`

`3. 헤더에서 jwt token 가져옴`

`4. 블랙리스트 검증`

`5. 토큰 검증`

 `6. 토큰에서 정보 추출`

`7. 로그인 && 헤더가 있는 경우`

`8. custom header 생성`

`9. 변경된 요청으로 체인 필터 진행`

# 서버 별 라우팅

1. application.yml로 라우팅 가능

<aside>
💡

```
server:
    port: 19091

spring:
    main:
        web-application-type: reactive
    application:
        name: gateway
    cloud:
        gateway:
            routes:
                - id: user
                  uri: lb://user
                  predicates:
                    - Path=/users/**, /auth/**

                - id: hub
                  uri: lb://hub
                  predicates:
                    - Path=/hubs/**, /companies/**, /shippers/**

                - id: product
                  uri: lb://product
                  predicates:
                    - Path=/products/**, /product-stocks/**, /product-stock-histories/**

                - id: order
                  uri: lb://order
                  predicates:
                    - Path=/orders/**, /payments/**, /payment-histories/**

                - id: delivery
                  uri: lb://delivery
                  predicates:
                    - Path=/deliveries/**, /delivery-route-histories/**

                - id: ainoti
                  uri: lb://ainoti
                  predicates:
                    - Path=/ai-request-histories/**, /slack-messages/**
            discovery:
                locator:
                    enabled: true

```

</aside>

장정: 코드 수정없이 라우팅 수정 가능

단점: 
1) run 해야 작동하는지 안하는지 구별 가능

2)조금이라도 틀리면 작동 안함

1. GatewayConfig 라우팅 가능

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/9681b260-eeff-420a-8d9e-148fa887ea0f/image.png)

장점: 디버깅 가능

단점: 수정시 코드 배포 후 재시작

따라서 둘다 가능하게 했지만, 기본 동작은 GatewayConfig 으로 처리

이유는 application.yml에 의존하기에는 게이트웨이가 라우팅을 담당하고 있어서 오류가 발생하면 안되기 때문

# 함수형 프로그래밍

게이트웨이는 reactive web flux를 사용.

비동기로 라우팅을 처리합니다.

따라서 비동기 함수형 프로그래밍으로 작성했습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/326b20aa-c725-4417-97f6-ec2b1b6ec503/image.png)

# GatewayJwtUtil 비동기 함수

JwtCommonUtil 를 인증 모듈에 넣어서 gateway와 auth 에서 공통으로 사용하도록 했습니다.

JwtCommonUtil를 주입 받아서 GatewayJwtUtil에서 비동기 함수로 재정의하여 사용했습니다.