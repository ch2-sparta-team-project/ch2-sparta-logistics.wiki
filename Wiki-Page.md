아래는 각 도메인 서비스별 세부사항에 대한 내용입니다.

# 🗃️ 1. Auth

## Info

Auth 애플리케이션은 사용자의 로그인, 회원가입 등 유저를 관리하는 기능을 제공합니다.

- Auth Application 기능
    - 회원가입
    - 유저 생성
    - 로그인
    - 유저 CRUD
    - 유저 JWT 발급

## 주요 로직

- 회원 가입
    - 기본적으로 업체 관리자(COMPANY_MANAGER) Role을 가진 유저만 토큰 없이 회원가입이 가능합니다
- 유저 생성
    - MASTER 권한으로 로그인 한 후 발급받은 토큰을 사용해 COMPANY_MANAGER 외의 Role을 가진 유저를 생성합니다.
- 로그인
    - user_name과 password를 통해 로그인합니다.
    - 해당 회원에 대한 userId, userName, slackId, role을 가진 토큰을 발급합니다.
- 유저 Read, Update, Delete 기능
    - 유저 정보에 대한 전체 조회, 삭제된 유저 조회, 수정, 삭제가 가능합니다.

## ERD

![image](https://github.com/user-attachments/assets/bef0902e-7615-4b58-a975-93466e3a8fc0)

## End Point

| 기능 | Method | URI | 참고 |
| --- | --- | --- | --- |
| 유저 생성 | POST | /api/v1/auth/sign-up |  |
| 회원가입 | POST | /api/v1/auth/sign-up/company |  |
| 로그인 | GET | /api/v1/auth/login |  |
| 패스워드 변경 | PUT | /api/v1/auth/users/password |  |
| 사용자 목록 전체 조회 | GET | /api/v1/auth/users |  |
|  삭제된 사용자 목록 전체 조회 | GET | /api/v1/auth/users/deletedList |  |
| 사용자 정보 단일 조회 | GET | /api/v1/auth/users/{userId} |  |
| 사용자 본인 정보 조회 | GET | /api/v1/auth/users/self |  |
| 사용자 정보 수정 | PATCH | /api/v1/auth/users |  |
| 사용자 정보 수정(마스터 권한) | PATCH | /api/v1/auth/users/{userId} |  |
| 회원 삭제 | DELETE | /api/v1/auth/users/delete |  |
| 회원 토큰 확인 | GET | /api/v1/auth/users/token |  |

## Table 명세서

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | 회원Id | userId | UUID | N |  |
|  | 삭제 여부 | isDeleted | boolean | N |  |
|  | 비밀번호 | password | VARCHAR | N |  |
|  | 역할 | role | ROLE | N |  |
|  | 슬랙Id | slackId | VARCHAR | N |  |
|  | 회원명 | userName | VARCHAR | N |  |

## Link

[[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)


# 🗃️ 2. Order

## Info

Order 애플리케이션은 주문 생성 및 주문 정보를 관리하는 기능을 제공합니다.

- Order Application 기능
    - 주문 CRUD
    - 주문 취소

## 주요 로직

- 주문 취소
    - Order 의 isRefund 컬럼이 true 가 된다. 이 외 정보가 삭제 수정되지 않는다.
    - Delivery의 DeliveryStatus 가 RETURNED 가 된다.
    - 담당 DeliveryManager 의 DeliveryStatus 가 NO_WORK 로 변경된다.
    - 담당 DeliverManager(허브 배송 담당자) 가  즉시 출발 허브로 돌아간다.
    - Order의 quantity 만큼 Product 가 회수된다.
- 주문 생성
    - 주문 정보를 통해 주문이 생성된다.
    - 주문 정보를 통해 Delivery가 생성된다.
    - Product의 수량이 quantity 만큼 감소한다.
- 주문 삭제
    - 주문 정보가 삭제된다.
    - 연관된 Delivery 가 삭제된다.

## ERD

![image](https://github.com/user-attachments/assets/8e195d39-424a-43c2-bd27-6b57c539748a)

## End Point

| 기능 | Method | URI | 참고 |
| --- | --- | --- | --- |
| 주문 생성 | POST | /api/v1/orders |  |
| 주문 조회 | GET | /api/v1/orders/{orderId} |  |
| 주문 목록 조회 | GET | /api/v1/orders |  |
| 주문 수정 | PUT | /api/v1/orders/{orderId} |  |
| 주문 삭제 | DELETE | /api/v1/orders/{orderId} |  |
| 주문 취소 | PATCH | /api/v1/orders/{orderId} |  |

## Table 명세서

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | id | id | UUID | N |  |
| FK (p_company) | 공급 업체 id | supplier_company_id | UUID | N |  |
| FK (p_company) | 수령 업체 id | receiver_company_id | UUID | N |  |
| FK (p_user) | 주문자id | user_id | UUID | N |  |
| FK (p_product) | 상품id | product_id | UUID | N |  |
| FK (p_delivery) | 배송id | delivery_id | UUID | N |  |
|  | 수량 | quantity | INTEGER | N |  |
|  | 요청 사항 | request_description | VARCHAR | Y |  |
|  | 반품 여부 | is_refunded | BOOLEAN | N |  |

## Link

[[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: order-service
  datasource:
    url: jdbc:postgresql://localhost:5432/sparta_logistics_order
    username: postgres
    password: pasword
    driver-class-name: org.postgresql.Driver
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true
  sql:
    init:
      mode: always
server:
  port: 19096

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
management:
  zipkin:
    tracing:
      endpoint: "http://localhost:9411/api/v2/spans"
  tracing:
    sampling:
      probability: 1.0

springdoc:
  api-docs:
    path: /api/v1/products/v3/api-docs
  swagger-ui:
    path: /api/v1/products/swagger-ui.html
```

위 내용을 Product Application application.yml에 작성 후 실행

### Config Server 적용

```yaml
spring:
  application:
    name: order-service
  profiles:
    active: local
  config:
    import: "configserver:"
  cloud:
    config:
      discovery:
        enabled: true
        service-id: config-server

# http://localhost:19097/actuator/refresh 사용을 위한 설정
# 코드 내 @RefreshScope 적용 필요
management:
  endpoints:
    web:
      exposure:
        include: refresh

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
```

위 내용을 Order Application application.yml에 작성 

Config Server config-repo 디렉토리 안 `order-service-local.yml` YML 설정 코드 작성 후 Config Server와 같이 실행

# 🗃️ 3. Delivery

## Info

Delivery 애플리케이션은 주문 생성 및 주문 정보를 관리하는 기능을 제공합니다.

- Delivery Application 기능
    - Delivery Create
    - Delivery RUD (미완성)
    - 배송 취소 (미완성)
    - DeliveryManager CRUD

## 주요 로직

- 배송 생성
    - 도착 주소를 이용해 도착지의 위도, 경도를 계산한다.
    - 목적지와 가장 가까운 허브를 찾는다.
    - 가장 가까운 허브의 중앙 허브를 찾는다. (가장 가까운 허브가 중앙이 아닐 경우에만)
    - 출발 허브의 중앙 허브를 찾는다. (출발 허브가 중앙이 아닐 경우에만)
    - 위에서 찾은 허브들을 통해 Delivery Route를 생성한다.
    - 출발 허브와 가장 가까운 HubDeliveryManager 를 배정한다.
    - 도착 허브의 CompanyDeliveryManager 를 배정한다.
    - 생성된 Delivery를 저장한다.
    - `추가해야 할 기능: 스케쥴링을 통해 배송 상태가 변경되도록 한다. 배송 매니저가 모두 일을 할 수 없을 경우의 처리를 추가한다.`
- 배송 취소
    - 주문 취소가 될 경우 배송 취소가 된다.
    - DeliveryStatus 를 RETURNED 로 변경한다.
    - DeliveryManager의 상태를 NO_WORK로 변경한다.
    - HubDeliveryManager를 출발 허브로 이동시킨다.
- 배송 삭제
    - Delivery를 삭제한 후 관련된 Delivery Route도 삭제한다.

## ERD

## End Point

기능 | Method | URI | 참고
-- | -- | -- | --
배송 생성 | POST | /api/v1/deliveries |  
배송 매니저 생성 | POST | /api/v1/delivery-managers |  
배송 매니저 조회 | GET | /api/v1/delivery-managers/{id} |  
배송 매니저 수정 | PATCH | /api/v1/delivery-managers/{id} |  
배송 매니저 삭제 | DELETE | /api/v1/delivery-managers/{id} |  


## Table 명세서

## p_delivery

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | id | id | UUID | N |  |
| FK (p_hub) | 출발 허브 id | source_hub_id | UUID | N |  |
| FK (p_hub) | 도착 허브 id | destination_hub_id | UUID | N |  |
| FK (p_order) | 주문id | order_id | UUID | N |  |
|  | 배송 상태 | status | VARCHAR | N | `WAITING_AT_HUB``MOVING_TO_HUB``ARRIVED_AT_HUB``MOVING_TO_COMPANY``DELIVERED``RETURNED` |
|  | 도착 주소 | address | VARCHAR | N |  |
|  | 수령인 이름 | recipient_name | VARCHAR | N |  |
|  | 수령인 slack id | recipient_slack_id | VARCHAR | N |  |
|  | 추정 도착 시간 | estimated_arrival_time | TIMESTAMP | N |  |
|  | 실제 도착 시간 | arrival_time | TIMESTAMP | Y |  |

## p_delivery_manager

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | user_id | id | UUID | N |  |
| FK (p_hub) | hub_id | hub_id | UUID | N |  |
|  | 배송 담당자 타입 | role | VARCHAR | N | `HUB_DELIVERY_MANAGER``COMPANY_DELIVERY_MANAGER` |
|  | 배송 담당자 상태 | status | VARCHAR | N | `IN_DELIVERY``IN_RESTING "NO_WORK` |
|  | 배송 순번 | turn | INTEGER | N |  |

## p_delivery_hub_to_hub_route

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | id | id | UUID | N |  |
| FK
(p_delivery_manager) | 허브 배달 담당자 id | hub_delivery_manager_id | UUID | N |  |
| FK (p_hub) | 출발 허브 id | soucre_hub_id | UUID | N |  |
| FK (p_hub) | 도착 허브 id | destination_hub_id | UUID | N |  |
| FK (p_delivery) | 배송 id | delivery_id | UUID | N |  |
|  | 순서 | sequence | INTEGER | N |  |
|  | 예상 거리 | estimated_distance | DOUBLE | N |  |
|  | 예상 소요 시간 | estimated_duration | BIGINT | N |  |
|  | 실제 거리 | distance | DOUBLE | Y |  |
|  | 실제 소요 시간 | duration | BIGINT | Y |  |

## P_delivery_hub_to_company_route

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | id | id | UUID | N |  |
| FK
(p_delivery_manager) | 업체 배달 담당자 id | company_delivery_manager_id | UUID | N |  |
| FK (p_hub) | 출발 허브 id | soucre_hub_id | UUID | N |  |
|  | 도착 주소 | destination_address | VARCHAR | N |  |
| FK (p_delivery) | 배송 id | delivery_id | UUID | N |  |
|  | 순서 | sequence | INTEGER | N |  |
|  | 예상 거리 | estimated_distance | DOUBLE | N |  |
|  | 예상 소요 시간 | estimated_duration | BIGINT | N |  |
|  | 실제 거리 | distance | DOUBLE | Y |  |
|  | 실제 소요 시간 | duration | BIGINT | Y |  |

## Link

[[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: delivery-service
  datasource:
    url: jdbc:postgresql://localhost:5432/sparta_logistics_delivery
    username: postgres
    password: pasword
    driver-class-name: org.postgresql.Driver
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true
  sql:
    init:
      mode: always
server:
  port: 19098

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
management:
  zipkin:
    tracing:
      endpoint: "http://localhost:9411/api/v2/spans"
  tracing:
    sampling:
      probability: 1.0

springdoc:
  api-docs:
    path: /api/v1/products/v3/api-docs
  swagger-ui:
    path: /api/v1/products/swagger-ui.html
```

위 내용을 Product Application application.yml에 작성 후 실행

### Config Server 적용

```yaml
spring:
  application:
    name: delivery-service
  profiles:
    active: local
  config:
    import: "configserver:"
  cloud:
    config:
      discovery:
        enabled: true
        service-id: config-server

# http://localhost:19097/actuator/refresh 사용을 위한 설정
# 코드 내 @RefreshScope 적용 필요
management:
  endpoints:
    web:
      exposure:
        include: refresh

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
```

위 내용을 Order Application application.yml에 작성 

Config Server config-repo 디렉토리 안 `order-service-local.yml` YML 설정 코드 작성 후 Config Server와 같이 실행
# 🗃️ 4. Product

## Info

Product 애플리케이션은 상품을 등록 및 정보를 관리하는 기능을 제공합니다.

- Product Application 기능
  - 상품 CRUD
  - 상품 검색 및 정렬

## ERD

![image](https://github.com/user-attachments/assets/fd6df804-0f03-4392-b9cc-4cccf3454975)

## End Point

기능 | Method | URI | 참고
-- | -- | -- | --
상품 생성 | POST | /api/v1/proudcts |  
상품 조회 | GET | /api/v1/products/{productId} |  
상품 목록 조회 | GET | /api/v1/products | reqeust param API 명세서 참고
상품 수정 | PUT | /api/v1/products/{productId} |  
상품 삭제 | DELETE | /api/v1/products/{productId} |  

## Link

[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)  
[Product_Swagger](http://localhost:19097/api/v1/products/swagger-ui/index.html)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: product-service
  data:
    redis:
      host: localhost
      port: 6379
      password: systempass
  datasource:
    url: jdbc:postgresql://localhost:5432/sparta_logistics_product
    username: postgres
    password: password
    driver-class-name: org.postgresql.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true

server:
  port: 19097

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
service:
  header:
    id: userId #FeignClient 호출 시 추가할 헤더 값(어드민) 환경변수 처리
    username: username
    role: role

management:
  zipkin:
    tracing:
      endpoint: "http://localhost:9411/api/v2/spans"
  tracing:
    sampling:
      probability: 1.0

springdoc:
  api-docs:
    path: /api/v1/products/v3/api-docs
  swagger-ui:
    path: /api/v1/products/swagger-ui.html
```

# 🗃️ 5. Slack

## Info

Slack 애플리케이션은 Slack 채널 안에 있는 특정 유저 혹은 채널에

봇을 통해 메세지를 보내는 기능입니다.

- Order Application 기능
    - Slack Message Create, Delete, Read
    - Slack Direct Message

## 주요 로직

- Chat 기능
    - Bot을 통해 원하는 채널에 원하는 메세지를 보낸다.
- DM 기능
    - 사용자의 Token값에서 SlackID를 통해 DM을 발신한다.
    - DM내용은 사용자가 지정할 수 있다.
- Message 삭제
    - isDeleted로 메세지를 삭제한다.
- Message 조회
    - 지금까지 보내진 메세지를 isDeleted를 기준으로 조회한다.

## ERD

![image](https://github.com/user-attachments/assets/8895f04e-5c0c-42c7-9fda-6f123ea7af50)

## End Point

| 기능 | Method | URI | 참고 |
| --- | --- | --- | --- |
| DM 발신 | POST | /api/v1/slack/DM |  |
| Chat 발신 | POST | /api/v1/slack/notice |  |
| 전체 메세지 조회 | GET | /api/v1/slack |  |
| 삭제된 메세지 조회 | GET | /api/v1/slack/deletedList |  |
| 메세지 삭제 | DELETE | /api/v1/slack/{Id} |  |

## Table 명세서

| 키 | 논리 | 물리 | 타입 | Null 허용 | 코멘트 |
| --- | --- | --- | --- | --- | --- |
| PK | id | id | UUID | N |  |
|  | 삭제 여부 | isDeleted | boolean | N |  |
|  | 발신 여부 | isSend | boolean | N |  |
|  | 메세지 | message | TEXT | N |  |
|  | 보낸 시간 | sendTime | TIME | N |  |
|  | slackId(email) | slackId | VARCHAR | N |  |
| FK | userId | userId | UUID | N |  |
|  | 유저 이름 | userName | VARCHAR | Y |  |

## Link

[[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)

## 실행 방법

Slack에서 발급 받은 slack: token 값을 application.yml에 삽입 후 실행

모든 API는 로그인 시 발급받은 JWT를 사용

# 🗃 6. Hub

## Info

Hub 애플리케이션은 허브 도메인의 생성,조회,수정,삭제를 관리하는 기능을 제공합니다.

- Hub Application 기능
    - 허브 CRUD
    - 허브 검색 및 정렬
    - 중앙 허브 할당, 해제
    - 중앙 허브, 인접 허브 연결
    - 허브 루트 CRUD

## ERD

![ch2-sparta-logistics-hub](https://github.com/user-attachments/assets/96c5681b-b40f-4b50-83a6-7e2aea978e3d)

## End Point

| 기능                | Method | URI           | 참고 |
|-------------------|--------|---------------| --- |
| 허브 생성             | POST   | /api/v1/hubs  |  |
| 허브 조회             | GET    | /api/v1/hubs/{hubId} |  |
| 허브 목록 조회          | GET    | /api/v1/hubs  | reqeust param API 명세서 참고 |
| 허브 수정             | PUT    | /api/v1/hubs/{hubId} |  |
| 허브 삭제             | DELETE | /api/v1/hubs/{hubId} |  |
| 허브 복원             | PATCH  | /api/v1/hubs/{hubId} |  |
| 중심 허브에 인접 허브 추가   | POST   | /api/v1/hubs/center/{hubId} |  |
| 중심 허브의 인접 허브 제거   | DELETE | /api/v1/hubs/center/{hubId} |  |
| 중심 허브 설정 활성화/비활성화 | PATCH  | /api/v1/hubs/center/{hubId} |  |
| 중심 허브 변경          | PUT    | /api/v1/hubs/center/{hubId} |  |
| 허브 경로 생성          | POST   | /api/v1/hubs/hub_route |  |
| 허브 경로 조회          | GET    | /api/v1/hubs/hub_route |  |
| 허브 경로 수정          | PUT    | /api/v1/hubs/hub_route |  |
| 허브 경로 삭제          | DELETE | /api/v1/hubs/hub_route |  |

## Table 명세서

### Hub

| 키 | 논리       | 물리        | 타입 | Null 허용 | 코멘트 |
|---|----------|-----------| --- | --- | --- |
| PK | id       | hub_id    | UUID | N |  |
| FK (p_user) | 허브 관리자   | user_id   | UUID | N |  |
|   | 이름       | name      | VARCHAR | N |  |
|   | 주소       | address   | VARCHAR | N |  |
|   | 위도       | latitude  | DOUBLE | N |  |
|   | 경도       | longtitude | DOUBLE | N |  |
|   | 중앙 허브 여부 | is_center     | BOOLEAN | N |  |

### Hub Route

| 키 | 논리       | 물리           | 타입      | Null 허용 | 코멘트 |
|---|----------|--------------|---------| --- | --- |
| PK | id       | hub_route_id | UUID    | N |  |
|FK (p_hub) | 출발 허브 id   | source_hub_id    | UUID    | N |  |
|FK (p_hub)   | 도착 허브 id     | destination_hub_id       | UUID    | N |  |
|   | 소요 시간       | duration      | Time    | N |  |
|   | 이동 거리(km)      | distance    | DOUBLE  | N |  |

## Link

[API_명세서](https://www.notion.so/cfb5b37f6580488ebb1cac5903333a56?pvs=21)

[Hub_Swagger](http://localhost:19094/api/v1/hubs/swagger-ui/index.html)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: hub-service
  data:
    redis:
      host: localhost
      port: 6379
      password: systempass
  datasource:
    url: jdbc:postgresql://localhost:5432/sparta_logistics_product
    username: postgres
    password: password
    driver-class-name: org.postgresql.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true

server:
  port: 19094

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
service:
  header:
    id: userId #FeignClient 호출 시 추가할 헤더 값(어드민) 환경변수 처리
    username: username
    role : role

management:
  zipkin:
    tracing:
      endpoint: "http://localhost:9411/api/v2/spans"
  tracing:
    sampling:
      probability: 1.0

springdoc:
  api-docs:
    path: /api/v1/hubs/v3/api-docs
  swagger-ui:
    path: /api/v1/hubs/swagger-ui.html
```

위 내용을 hub Application application.yml에 작성 후 실행

### Config Server 적용

```yaml
spring:
  application:
    name: hub-service #이름 지정
  profiles:
    active: local #Config YML dev, local.... 선택
  config:
    import: "configserver:" #Config YML Import 지정
  cloud:
    config:
      discovery:
        enabled: true
        service-id: config-server #Config Server 이름

# http://localhost:19094/actuator/refresh 사용을 위한 설정
# 코드 내 @RefreshScope 적용 필요
management:
  endpoints:
    web:
      exposure:
        include: refresh

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
```

위 내용을 Product Application application.yml에 작성

Config Server config-repo 디렉토리 안 `hub-service-local.yml` YML 설정 코드 작성 후 Config Server와 같이 실행

# 🗃 7. Company

## Info

Company 애플리케이션은 업체 도메인의 생성,조회,수정,삭제를 관리하는 기능을 제공합니다.

- Hub Application 기능
    - 업체 CRUD
    - 업체 검색 및 정렬

## ERD

![ch2-sparta-logistics-company](https://github.com/user-attachments/assets/3605398b-f48a-4e61-94e5-ace4c7826512)

## End Point

| 기능       | Method | URI                           | 참고                       |
|----------|--------|-------------------------------|--------------------------|
| 업체 생성    | POST   | /api/v1/companies             |                          |
| 업체 조회    | GET    | /api/v1/companies/{companyId} |                          |
| 업체 목록 조회 | GET    | /api/v1/companies             | reqeust param API 명세서 참고 |
| 업체 수정    | PUT    | /api/v1/companies/{companyId} |                          |
| 업체 삭제    | DELETE | /api/v1/companies/{companyId} |                          |
| 업체 복원    | PATCH  | /api/v1/companies/{companyId} |                          |

## Table 명세서

### Company

| 키           | 논리         | 물리            | 타입       | Null 허용 | 코멘트                |
|-------------|------------|---------------|----------|---------|--------------------|
| PK	         | id	        | id            | 	UUID    | 	N      |
| FK (p_user) | 	업체 담당자    | id            | 	user_id | 	UUID   | 	N                 |
| FK (p_hub)  | 	등록된 허브 id | 	hub_id       | 	UUID    | 	N      |
|             | 	업체 이름     | 	company_name | VARCHAR  | 	N      |
|             | address    | 	address	     | VARCHAR  | 	N      |
|             | 업체 타입      | 	role	        | VARCHAR  | 	N	     | PRODUCER, CONSUMER |
|             | 위도         | latitude      | DOUBLE   | N       |                    |
|             | 경도         | longtitude    | DOUBLE   | N       |                    |
|             | 전화번호	      | phone	        | VARCHAR  | 	N	     |

## Link

[API_명세서](https://www.notion.so/cfb5b37f6580488ebb1cac5903333a56?pvs=21)

[Company_Swagger](http://localhost:19095/api/v1/companies/swagger-ui/index.html)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: company-service
  datasource:
    url: jdbc:postgresql://localhost:5432/sparta_logistics_product
    username: postgres
    password: password
    driver-class-name: org.postgresql.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true

server:
  port: 19095

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
service:
  header:
    id: userId #FeignClient 호출 시 추가할 헤더 값(어드민) 환경변수 처리
    username: username
    role: role

management:
  zipkin:
    tracing:
      endpoint: "http://localhost:9411/api/v2/spans"
  tracing:
    sampling:
      probability: 1.0

springdoc:
  api-docs:
    path: /api/v1/companies/v3/api-docs
  swagger-ui:
    path: /api/v1/companies/swagger-ui.html
```

위 내용을 Company Application application.yml에 작성 후 실행

### Config Server 적용

```yaml
spring:
  application:
    name: company-service #이름 지정
  profiles:
    active: local #Config YML dev, local.... 선택
  config:
    import: "configserver:" #Config YML Import 지정
  cloud:
    config:
      discovery:
        enabled: true
        service-id: config-server #Config Server 이름

# http://localhost:19094/actuator/refresh 사용을 위한 설정
# 코드 내 @RefreshScope 적용 필요
management:
  endpoints:
    web:
      exposure:
        include: refresh

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/
```

위 내용을 Company Application application.yml에 작성

Config Server config-repo 디렉토리 안 `company-service-local.yml` YML 설정 코드 작성 후 Config Server와 같이 실행
# 🗃️ 8. AI

## Info

GEMINI를 활용해 최종 발송 시한을 예측한 정보를 제공합니다.

- Product Application 기능
    - GEMINI 호출

## End Point

기능 | Method | URI         | 참고
-- | -- |-------------| -
상품 생성 | POST | /api/v1/api |

## Link

[API_명세서](https://www.notion.so/API-cfb5b37f6580488ebb1cac5903333a56?pvs=21)  
[AI_Swagger](http://localhost:19099/swagger-ui/index.html)

## 실행 방법

### Config Server 적용 안 하는 경우

```yaml
spring:
  application:
    name: ai-service
server:
  port: 19099

eureka:
  client:
    service-url:
      defaultZone: http://localhost:19090/eureka/

gemini:
  api:
    url: https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent
    key: key #GEMINI KEY 발급

resilience4j:
  circuitbreaker:
    configs:
      default:
        registerHealthIndicator: true
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 5
        minimumNumberOfCalls: 5
        slowCallRateThreshold: 100
        slowCallDurationThreshold: 60000
        failureRateThreshold: 50
        permittedNumberOfCallsInHalfOpenState: 3
        waitDurationInOpenState: 20s

management:
  endpoints:
    web:
      exposure:
        include: prometheus
  prometheus:
    metrics:
      export:
        enabled: true

openai:
  api:
    url: https://api.openai.com/v1/chat/completions
    key: key #GPT key 발급

springdoc:
  api-docs:
    path: /v3/api-docs
  swagger-ui:
    path: /swagger-ui.html
```
