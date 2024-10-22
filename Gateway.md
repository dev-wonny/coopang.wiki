## Gateway filter

### Gateway filter logic

1. JWT 검증이 필요 없는 URL 체크
    - JWT 검증이 필요 없는 URL은 excluded-paths에 정의되어 있으며, 해당 경로는 필터를 통과합니다.


2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청
    - 로그인 시도 중이지만 헤더에 JWT 토큰이 없는 경우, 인증 서버로 로그인 요청을 보냅니다.


3. 헤더에서 jwt token 가져옴
    - 헤더에서 JWT 토큰을 추출하여 처리합니다.


4. 블랙리스트 검증
    - Redis에 저장된 블랙리스트를 통해 로그아웃된 JWT 토큰인지 검증합니다.


5. 토큰 검증
    - JWT 토큰의 유효성을 검증합니다.


6. 토큰에서 정보 추출
    - JWT 토큰에서 userId, userRole, userEmail 등의 정보를 추출합니다.


7. 로그인 && 헤더가 있는 경우
    - 로그인 중이고, 헤더에 JWT 토큰이 있는 경우 별도 비밀번호 검증 로직을 타지 않고 처리합니다.


8. custom header 생성
    - 사용자 정보를 바탕으로 커스텀 헤더(userId, userRole, userEmail)를 생성하여 다음 요청에 추가합니다.


9. 변경된 요청으로 체인 필터 진행
    - JWT 검증 및 헤더 설정이 완료된 후, 변경된 요청을 다음 필터 체인으로 전달합니다.
---

# 서버 별 라우팅

### 1. application.yml을 통한 라우팅

💡

```yml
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
            discovery:
                locator:
                    enabled: true

```


- 장정: 코드 수정 없이 라우팅 경로 수정 가능
- 단점: 
  - 잘못된 설정 시 오류를 디버깅하기 어려움
  - 조금이라도 틀리면 작동 안함

### 2. GatewayConfig를 통한 라우팅

```java
@Configuration
public class GatewayConfig {

    @Bean
    public RouteLocator gatewayRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("user", r -> r.path("/users/**", "/auth/**")
                .uri("lb://user"))
            .route("hub", r -> r.path("/hubs/**", "/companies/**", "/shippers/**")
                .uri("lb://hub"))
            .route("product", r -> r.path("/products/**", "/product-stocks/**", "/product-stock-histories/**")
                .uri("lb://product"))
            .route("order", r -> r.path("/orders/**", "/payments/**", "/payment-histories/**")
                .uri("lb://order"))
            .route("delivery", r -> r.path("/deliveries/**", "/delivery-route-histories/**")
                .uri("lb://delivery"))
            .route("ainoti", r -> r.path("/ai-request-histories/**", "/slack-messages/**")
                .uri("lb://ainoti"))
            .build();
    }
}
```

- 장점: 디버깅 및 테스트가 용이
- 단점: 코드 수정 시 배포 필요

### 결론
- 둘 다 가능하지만, 게이트웨이의 기본 라우팅은 GatewayConfig에서 처리하며, 안정성을 위해 직접 코드에서 라우팅 설정을 관리합니다.
### 이유
- application.yml에 의존하기에는 게이트웨이가 라우팅을 담당하고 있어서 오류가 발생하면 안되기 때문

---


## 함수형 프로그래밍

- 게이트웨이는 reactive web flux를 사용.
- 비동기로 라우팅을 처리합니다.
- 따라서 비동기 함수형 프로그래밍으로 작성했습니다.

### JwtAuthenticationFilter
- 비동기 방식으로 JWT 검증 및 헤더 설정을 처리하는 필터입니다.

```java
@Slf4j
@Component
public class JwtAuthenticationFilter implements GlobalFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        final String path = exchange.getRequest().getURI().getPath();

        return Mono.defer(() -> {
                // 1. JWT 검증이 필요 없는 URL 체크
                if (isExcludedPath(path)) {
                    return chain.filter(exchange);
                }

                // 2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청
                if (path.equals(USER_LOGIN_PATH) && !StringUtils.hasText(exchange.getRequest().getHeaders().getFirst(AUTHORIZATION_HEADER))) {
                    return chain.filter(exchange);
                }

                // 3. 헤더에서 jwt token 가져옴
                return jwtUtil.getTokenFromHeaderAsync(exchange);
            })
            // 4. 블랙리스트 검증
            .flatMap(token ->
                redisService.isBlacklistedToken(String.valueOf(token))
                    .filter(isBlackList -> !isBlackList)
                    .switchIfEmpty((Mono.error(new JwtValidationException("JWT token is blacklisted: " + token))))
                    // 5. 토큰 검증
                    .flatMap(isValid -> jwtUtil.getValidateClaimsFromTokenAsync(String.valueOf(token)))

                    .flatMap(claims -> {
                        // 6. 토큰에서 정보 추출
                        final String userId = Optional.ofNullable(claims.getSubject())
                            .orElseThrow(() -> new JwtValidationException("Invalid JWT token: Missing userId"));
                        final String userRole = Optional.ofNullable(claims.get(ROLE_KEY, String.class))
                            .orElseThrow(() -> new JwtValidationException("Invalid JWT token: Missing userRole"));
                        final String userEmail = Optional.ofNullable(claims.getId())
                            .orElseThrow(() -> new JwtValidationException("Invalid JWT token: Missing userEmail"));

                        // 7. 로그인 && 헤더가 있는 경우
                        if (path.equals(USER_LOGIN_PATH)) {
                            return exchange.getResponse().setComplete();
                        }

                        // 8. custom header 생성
                        ServerWebExchange modifiedExchange = setCustomHeader(exchange, HeaderResponseDto.of(String.valueOf(token), userEmail, userId, userRole));

                        // 9. 변경된 요청으로 체인 필터 진행
                        return chain.filter(modifiedExchange);
                    })

            )
            .onErrorMap(e -> {
                log.error("JWT 검증 중 오류 발생. 경로: {}, 에러 메시지: {}", exchange.getRequest().getURI().getPath(), e.getMessage());
                return new JwtValidationException("Error during JWT token validation: " + e.getMessage());
            });
    }
}

```

---

## GatewayJwtUtil 비동기 함수

- JwtCommonUtil 를 인증 모듈에 넣어서 gateway와 auth 에서 공통으로 사용하도록 했습니다.
- JwtCommonUtil를 주입 받아서 GatewayJwtUtil에서 비동기 함수로 재정의하여 사용했습니다.

### GatewayJwtUtil
- 비동기 방식으로 JWT 토큰을 검증하고 정보를 추출하는 유틸리티 클래스입니다.
```java

@Slf4j(topic = "GatewayJwtUtil")
@Component
public class GatewayJwtUtil {
    private final JwtCommonUtil jwtCommonUtil;

    public GatewayJwtUtil(JwtCommonUtil jwtCommonUtil) {
        this.jwtCommonUtil = jwtCommonUtil;
    }

    // 토큰 검증 - 비동기
    public Mono<Boolean> validateToken(String token) {
        return jwtCommonUtil.validateTokenAsync(token);
    }

    // 헤더에서 JWT 추출 - WebFlux (비동기 방식으로 개선)
    public Mono<String> getTokenFromHeaderAsync(ServerWebExchange exchange) {
        return Mono.defer(() -> {
            try {
                final String token = jwtCommonUtil.extractTokenFromExchange(exchange);
                if (!StringUtils.hasText(token)) {
                    return Mono.error(new JwtValidationException("JWT token is empty"));
                }
                return Mono.just(token);
            } catch (Exception e) {
                return Mono.error(new JwtValidationException("Error extracting JWT token: " + e.getMessage()));
            }
        });
    }
}
```