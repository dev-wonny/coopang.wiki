```
com.example.myapp
├── application
│   ├── service
│   │   └── OrderService.java
│   ├── dto
│   │   └── OrderDTO.java
├── domain
│   ├── model
│   │   ├── Order.java
│   │   ├── Product.java
│   │   └── ValueObject.java
│   ├── repository
│   │   └── OrderRepository.java
│   └── service
│       └── OrderDomainService.java
├── infrastructure
│   ├── repository
│   │   ├── JpaOrderRepository.java
│   │   └── OrderRepositoryImpl.java
│   ├── configuration
│   │   └── DatabaseConfig.java
│   └── messaging
│       └── KafkaMessageProducer.java
└── presentation
    ├── controller
    │   └── OrderController.java
    └── request
        └── OrderRequest.java

```


```
src/main/java
    └── com
        └── coopang
            └── user
                ├── domain
                │   ├── model
                │   ├── repository
                │   └── service
                ├── application
                │   └── service
                ├── infrastructure
                │   ├── persistence
                │   ├── external
                │   └── security
                │       ├── PasswordConfig.java
                │       └── WebSecurityConfig.java
                └── web
                    ├── controller
                    └── dto

```