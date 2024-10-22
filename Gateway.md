## Gateway filter

### Gateway filter logic
1. JWT 검증이 필요 없는 URL 체크`
    - JWT 검증이 필요 없는 URL은 excluded-paths에 정의되어 있으며, 해당 경로는 필터를 통과합니다.
2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청`
    - 로그인 시도 중이지만 헤더에 JWT 토큰이 없는 경우, 인증 서버로 로그인 요청을 보냅니다.
3. 헤더에서 jwt token 가져옴`
    - 헤더에서 JWT 토큰을 추출하여 처리합니다.
4. 블랙리스트 검증`
    - Redis에 저장된 블랙리스트를 통해 로그아웃된 JWT 토큰인지 검증합니다.
5. 토큰 검증`
    - JWT 토큰의 유효성을 검증합니다.
6. 토큰에서 정보 추출`
    - JWT 토큰에서 userId, userRole, userEmail 등의 정보를 추출합니다.
7. 로그인 && 헤더가 있는 경우`
    - 로그인 중이고, 헤더에 JWT 토큰이 있는 경우 별도 비밀번호 검증 로직을 타지 않고 처리합니다.
8. custom header 생성`
    - 사용자 정보를 바탕으로 커스텀 헤더(userId, userRole, userEmail)를 생성하여 다음 요청에 추가합니다.
9. 변경된 요청으로 체인 필터 진행`
    - JWT 검증 및 헤더 설정이 완료된 후, 변경된 요청을 다음 필터 체인으로 전달합니다.
---

## Gateway 시나리오

#### 회원가입
> `1. JWT 검증이 필요 없는 URL 체크` -> Auth&User server 회원가입
```yml
jwt:
    excluded-paths:
        - /get
        - /post
        - /users/v1/join
        - /swagger-ui
        - /v3/api-docs
        - /actuator
```

#### 로그인 (Header : no include JWT Token)
- 헤더에 JWT 토큰이 없으면 인증 서버로 로그인 요청을 보냅니다.
> 1. JWT 검증이 필요 없는 URL 체크` -> 통과
> 2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청` -> Auth&User server 로그인 요청
- Auth&User server 에서 아이디와 비번이 일치하는 체크한 후 JWT Token을 쿠키에 담아 리턴합니다.

#### 로그인 (Header : include JWT Token)
- JWT 토큰이 헤더에 포함된 경우, 토큰을 검증하고 정보를 추출하여 처리합니다.
- 로그인시 아이디와 비번을 보내지 않습니다. 비밀번호 검증 로직을 타지 않습니다

> 1. JWT 검증이 필요 없는 URL 체크` -> 통과
> 2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청` -> 해당 아님
> 3. 헤더에서 jwt token 가져옴`
> 4. 블랙리스트 검증` -> 로그아웃을 처리한 jwt token 인지 검증합니다.
> 5. 토큰 검증` -> 유효한 jwt token 인지 검증합니다.
> 6. 토큰에서 정보 추출`
> 7. 로그인 && 헤더가 있는 경우` -> 로그인이 성공했다고 리턴합니다.(로그인시 아이디와 비번을 보내지 않습니다. 비밀번호 검증 로직을 타지 않습니다)

#### 서버 별 요청 라우팅
- 로그인 후에는 각 서버로의 요청이 JWT 토큰을 포함한 상태로 전달됩니다. JWT 검증을 거친 후 해당 서버로 라우팅됩니다.
- 로그인 이후 frontend에서 Jwt Token을 보내고 있다고 가정합니다.
- user, hub, shipper, company, product, order, payment, delivery, ainoti 요청인 경우에 해당합니다.

> 1. JWT 검증이 필요 없는 URL 체크` -> 통과
> 2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청` -> 해당 아님
> 3. 헤더에서 jwt token 가져옴`
> 4. 블랙리스트 검증` -> 통과
> 5. 토큰 검증` -> 통과
> 6. 토큰에서 정보 추출` -> userId, userRole, userEmail 얻음
> 7. 로그인 && 헤더가 있는 경우` -> 통과
> 8. custom header 생성` -> 헤더에 userId, userRole을 포함하여 요청한 서버로 라우팅합니다.


#### 로그아웃, 블랙리스트 token
- JWT 토큰이 블랙리스트에 포함된 경우, 해당 토큰으로의 요청은 처리되지 않으며, 유효 시간이 일치하도록 Redis에 저장된 블랙리스트 유효 시간도 1시간입니다.
- 로그인 이후 frontend에서 Jwt Token을 보내고 있다고 가정합니다.
- 유저 정보 조회를 한다고 가정하겠습니다.

> 1. JWT 검증이 필요 없는 URL 체크` -> 통과
> 2. 로그인 && 헤더가 없는 경우: 인증 서버로 로그인 요청` -> 해당 아님
> 3. 헤더에서 jwt token 가져옴`
> 4. 블랙리스트 검증` -> redis에 등록된 로그아웃 jwt token을 체크합니다. 

- jwt 유효시간 1시간, redis blackList 유효시간 1시간
- 유효 시간이 일치하기 때문에 jwt token을 재사용하지 못합니다.
- 이미 로그아웃한 jwt Token을 재사용하지 못하도록 검증합니다.
- JwtValidationException "JWT token is blacklisted: " + token 반환합니다.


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


- 장정: 코드 수정 없이 라우팅 경로 수정 가능
- 단점: 
  - 잘못된 설정 시 오류를 디버깅하기 어려움
  - 조금이라도 틀리면 작동 안함

### 2. GatewayConfig를 통한 라우팅

```java
package com.coopang.gateway.config;

import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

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
package com.coopang.gateway.filter;

import static com.coopang.authcommon.constants.AuthConstants.AUTHORIZATION_HEADER;
import static com.coopang.authcommon.constants.AuthConstants.ROLE_KEY;
import static com.coopang.authcommon.constants.AuthConstants.USER_LOGIN_PATH;
import static com.coopang.coredata.user.constants.HeaderConstants.HEADER_RESPONSE_DTO;
import static com.coopang.coredata.user.constants.HeaderConstants.HEADER_TOKEN;
import static com.coopang.coredata.user.constants.HeaderConstants.HEADER_USER_EMAIL;
import static com.coopang.coredata.user.constants.HeaderConstants.HEADER_USER_ID;
import static com.coopang.coredata.user.constants.HeaderConstants.HEADER_USER_ROLE;

import com.coopang.gateway.config.JwtProperties;
import com.coopang.gateway.error.JwtValidationException;
import com.coopang.gateway.jwt.GatewayJwtUtil;
import com.coopang.gateway.response.HeaderResponseDto;
import com.coopang.gateway.user.service.RedisService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.gateway.filter.GatewayFilterChain;
import org.springframework.cloud.gateway.filter.GlobalFilter;
import org.springframework.stereotype.Component;
import org.springframework.util.ObjectUtils;
import org.springframework.util.StringUtils;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

import java.util.Optional;

@Slf4j
@Component
public class JwtAuthenticationFilter implements GlobalFilter {
    private final GatewayJwtUtil jwtUtil;
    private final RedisService redisService;
    private final JwtProperties jwtProperties;

    public JwtAuthenticationFilter(GatewayJwtUtil jwtUtil, RedisService redisService, JwtProperties jwtProperties) {
        this.jwtUtil = jwtUtil;
        this.redisService = redisService;
        this.jwtProperties = jwtProperties;
    }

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

    private boolean isExcludedPath(String path) {
        return jwtProperties.getExcludedPaths().stream().anyMatch(path::contains);
    }

    private void setResponseHeader(ServerWebExchange exchange) {
        HeaderResponseDto headerResponseDto = exchange.getAttribute(HEADER_RESPONSE_DTO);

        if (!ObjectUtils.isEmpty(headerResponseDto)) {
            setCustomHeader(exchange, headerResponseDto);
            log.info("Post Filter: Added headers with UserId: {}, UserRole: {}, UserEmail: {}, Token: {}",
                headerResponseDto.getUserId()
                , headerResponseDto.getUserRole()
                , headerResponseDto.getUserEmail()
                , headerResponseDto.getToken()
            );
        }
    }

    private ServerWebExchange setCustomHeader(ServerWebExchange exchange, HeaderResponseDto responseDto) {
        exchange.mutate()
            .request(exchange.getRequest().mutate()
                .header(HEADER_USER_ID, responseDto.getUserId())
                .header(HEADER_USER_EMAIL, responseDto.getUserEmail())
                .header(HEADER_USER_ROLE, responseDto.getUserRole())
                .header(HEADER_TOKEN, responseDto.getToken())
                .build())
            .build();
        return exchange;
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
package com.coopang.gateway.jwt;

import static com.coopang.authcommon.constants.AuthConstants.ROLE_KEY;

import com.coopang.authcommon.jwt.JwtCommonUtil;
import com.coopang.gateway.error.JwtValidationException;
import io.jsonwebtoken.Claims;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.ResponseCookie;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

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

    // 헤더에서 JWT 추출 - WebFlux
    public String getTokenFromHeader(ServerWebExchange exchange) {
        return jwtCommonUtil.extractTokenFromExchange(exchange);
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

    // 토큰에서 Claims 추출 - 비동기
    public Mono<Claims> getClaimsAsync(String token) {
        return jwtCommonUtil.getClaimsAsync(token);
    }

    // 토큰 검증 & Claims 추출 - 비동기
    public Mono<Claims> getValidateClaimsFromTokenAsync(String token) {
        return jwtCommonUtil.getValidateClaimsFromTokenAsync(token);
    }

    // 헤더의 JWT에서 Claims 추출 - 비동기
    public Mono<Claims> getClaimsFromExchange(ServerWebExchange exchange) {
        return jwtCommonUtil.getClaimsAsync(jwtCommonUtil.extractTokenFromExchange(exchange));
    }

    // Claims에서 사용자 ID 추출 - 비동기
    public Mono<String> getUserIdFromClaims(Mono<Claims> claimsMono) {
        return claimsMono.map(Claims::getSubject);
    }

    // Claims에서 사용자 역할(Role) 추출 - 비동기
    public Mono<String> getUserRoleFromClaims(Mono<Claims> claimsMono) {
        return claimsMono.map(claims -> claims.get(ROLE_KEY, String.class));
    }

    // Claims에서 사용자 이메일 추출 - 비동기
    public Mono<String> getUserEmailFromClaims(Mono<Claims> claimsMono) {
        return claimsMono.map(Claims::getId);
    }

    // JWT에서 사용자 ID 추출 - 비동기
    public Mono<String> getUserId(ServerWebExchange exchange) {
        return jwtCommonUtil.getClaimsAsync(jwtCommonUtil.extractTokenFromExchange(exchange))
            .map(Claims::getSubject);
    }

    // JWT에서 사용자 역할(Role) 추출 - 비동기
    public Mono<String> getUserRole(ServerWebExchange exchange) {
        return jwtCommonUtil.getClaimsAsync(jwtCommonUtil.extractTokenFromExchange(exchange))
            .map(claims -> claims.get(ROLE_KEY, String.class));
    }

    // JWT에서 사용자 이메일 추출 - 비동기
    public Mono<String> getUserEmail(ServerWebExchange exchange) {
        return jwtCommonUtil.getClaimsAsync(jwtCommonUtil.extractTokenFromExchange(exchange))
            .map(Claims::getId);
    }

    // JWT 토큰 만료 여부 확인 - 비동기
    public Mono<Boolean> isTokenExpiredAsync(String token) {
        return jwtCommonUtil.isTokenExpiredAsync(token);
    }

    public ResponseCookie expireAuthorizationCookie() {
        return jwtCommonUtil.expireAuthorizationCookie();
    }
}
```