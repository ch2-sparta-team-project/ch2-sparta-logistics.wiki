# 프로젝트 실행 가이드

본 가이드는 프로젝트 실행을 위한 환경 설정 및 실행 방법을 단계별로 안내합니다.  
프로젝트를 정상적으로 구동하기 위해서는 `Redis(6379)`, `PostgreSQL(5432)`, `Zipkin(9411)`이 실행 중이어야 합니다.

## 사전 준비 사항

- **Git**: 프로젝트를 클론하기 위해 필요합니다.
- **JDK 17 이상**: Spring Boot 애플리케이션 실행을 위해 필요합니다.
- **Docker** 및 **Docker Compose**: Redis, PostgreSQL, Zipkin 등의 인프라 서비스 컨테이너 실행을 위해 필요합니다.

## 1. 프로젝트 클론

```bash
git clone https://github.com/ch2-sparta-team-project/ch2-sparta-logistics.git
```
## 2. Docker 및 Docker Compose 설치

### Docker 설치
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce
sudo docker --version
```
### Docker Compose 설치
```
sudo curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## 3. Redis, PostgreSQL, Zipkin 컨테이너 실행

해당 프로젝트 디렉토리에 `docker-compose.yml` 파일이 있다고 가정합니다.  
`docker-compose.yml` 예시는 다음과 같습니다(필요 시 수정):

```yaml
version: '3.8'
services:
  redis:
    image: redis:6.2
    container_name: redis
    ports:
      - "6379:6379"
    command: redis-server --requirepass password

  postgres:
    image: postgres:14
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: sparta_logistics_product
    ports:
      - "5432:5432"

  zipkin:
    image: openzipkin/zipkin:2.23
    container_name: zipkin
    ports:
      - "9411:9411"
```
위와 같이 설정 후 다음 명령어로 컨테이너를 실행합니다.

```bash
docker-compose up -d 
```
명령어 실행 후 `docker ps`를 통해 컨테이너들이 정상적으로 실행되고 있는지 확인합니다.

## 4. 애플리케이션 실행 전 설정 확인

-   `application.yml`  파일 내 데이터베이스, Redis, Zipkin 관련 설정이 `docker-compose`로 실행된 컨테이너와 일치하는지 확인합니다. 
- 비밀번호 등 설정이 다르다면 /com.sparta_logistics.config/src/main/resources/config-repo 에 존재하는 yml 파일의 설정을 수정해야 합니다.
   -   예:
        -   Redis 호스트: `localhost:6379`
        -   PostgreSQL 호스트: `localhost:5432`
        -   Zipkin 엔드포인트: `localhost:9411`

## 5. 애플리케이션 실행

이제 Spring Boot 애플리케이션을 실행할 수 있습니다.

### Gradle 프로젝트 실행
* 아래 명령어를 통해 demo -> config -> 각 service 순서로 실행해야 합니다.
```bash
./gradlew bootRun
```

## 6. 확인

-   브라우저 또는 API 클라이언트(예: Postman)를 사용하여 애플리케이션 endpoint 접근이 가능한지 확인합니다.

## 7. 추가 DB 입력 정보
* database는 service별로 사용하며 분산 db가 아닌 스키마로 나누어집니다.
```sql
create database sparta_logistics_auth
create database sparta_logistics_company
create database sparta_logistics_delivery
create database sparta_logistics_hub
create database sparta_logistics_order
create database sparta_logistics_product
create database sparta_logistics_slack
```
* 초기 ddl-auth 설정은 create 입니다.
* 정상적인 실행을 위해서는 초기 DB 정보가 필요하며 아래는 데이터의 Insert Query 입니다.
* 서비스 사용 용도에 맞게 커스텀하여 사용할 수 있습니다.

* Hub 기본 데이터 17개 삽입 쿼리문
```sql
insert into p_hub (is_center, latitude, longitude, created_at, deleted_at, updated_at,
                   center_hub_id, p_hub_id, user_id, address, created_by, deleted_by, name,
                   updated_by)
values
    -- 경기 남부가 중앙 허브
    (true, 37.1896213142136, 127.375050006958, now(), null, now(), '00b3aa2f-badc-4a80-b580-2096f464827a', '00b3aa2f-badc-4a80-b580-2096f464827a',gen_random_uuid(), '경기도 이천시 덕평로 257-21', null, null, '경기 남부 센터', null),
    (false, 37.6403771056018, 126.87379545786, now(), null, now(), '00b3aa2f-badc-4a80-b580-2096f464827a', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd',gen_random_uuid(), '경기도 고양시 덕양구 권율대로 570', null, null, '경기 북부 센터', null),
    (false, 37.4742027808565, 127.123621185562, now(), null, now(), '00b3aa2f-badc-4a80-b580-2096f464827a', 'ed0469e2-3640-48a9-a847-aba828f6a8ed',gen_random_uuid(), '서울특별시 송파구 송파대로 55', null, null, '서울특별시 센터', null),
    (false, 37.4560499608337, 126.705255744089, now(), null, now(), '00b3aa2f-badc-4a80-b580-2096f464827a', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f',gen_random_uuid(), '인천 남동구 정각로 29', null, null, '인천광역시 센터', null),
    (false, 37.8800729197963, 127.727907820318, now(), null, now(), '00b3aa2f-badc-4a80-b580-2096f464827a', 'b283b23c-2099-4ced-83dc-410e365e8963',gen_random_uuid(), '강원특별자치도 춘천시 중앙로 1', null, null, '강원특별자치도 센터', null),
    -- 대전이 중앙 허브
    (true, 36.3503849976553, 127.384633005948, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'ee0147aa-42b5-43f1-b944-ecb9b907271a',gen_random_uuid(), '대전 서구 둔산로 100', null, null, '대전광역시 센터', null),
    (false, 36.6353867908159, 127.491428436987, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '5a615071-c41d-4208-9309-d5427fbd18fa',gen_random_uuid(), '충북 청주시 상당구 상당로 82', null, null, '충청북도 센터', null),
    (false, 36.6590666265439, 126.672978750559, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '96dba43d-4d48-428e-9b4d-a225f6cde530',gen_random_uuid(), '충남 홍성군 홍북읍 충남대로 21', null, null, '충청남도 센터', null),
    (false, 36.4800579897497, 127.289039408864, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7',gen_random_uuid(), '세종특별자치시 한누리대로 2130', null, null, '세종특별자치시 센터', null),
    (false, 34.8174988528003, 126.465423854957, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce',gen_random_uuid(), '전남 무안군 삼향읍 오룡길 1', null, null, '전라남도 센터', null),
    (false, 35.8194621650578, 127.106396942356, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'f3142311-7d8a-41ff-8688-8ab3cd674b76',gen_random_uuid(), '전북특별자치도 전주시 완산구 효자로 225', null, null, '전북특별자치도 센터', null),
    (false, 35.1600994105234, 126.851461925213, now(), null, now(), 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '5d5512a9-63fb-47e0-a412-34c2c1b937c3',gen_random_uuid(), '광주 서구 내방로 111', null, null, '광주광역시 센터', null),
    -- 대구가 중앙 허브
    (true, 35.8758849492106, 128.596129208483, now(), null, now(), '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '4d38dbf8-3cc9-429b-8297-b906bcc90d06',gen_random_uuid(), '대구 북구 태평로 161', null, null, '대구광역시 센터', null),
    (false, 35.117605126596, 129.045060216345, now(), null, now(), '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9',gen_random_uuid(), '부산 동구 중앙대로 206', null, null, '부산광역시 센터', null),
    (false, 35.5379472830778, 129.311256608093, now(), null, now(), '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '56a4a600-6f49-49bc-8a12-7b863b61c265',gen_random_uuid(), '울산 남구 중앙로 201', null, null, '울산광역시 센터', null),
    (false, 36.5761205474728, 128.505722686385, now(), null, now(), '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '783a8813-e909-47eb-a6a1-f901a26330a5',gen_random_uuid(), '경북 안동시 풍천면 도청대로 455', null, null, '경상북도 센터', null),
    (false, 35.2378032514675, 128.691940442146, now(), null, now(), '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '01280f59-10de-40b0-8902-49bd8a8fa58d',gen_random_uuid(), '경남 창원시 의창구 중앙대로 300', null, null, '경상남도 센터', null);

```

* Hub Route 기본 데이터 삽입 쿼리문
```sql
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (26, '00:26:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '22470468-07cd-4544-bc8f-3df5b369709a', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', '대전광역시 센터', '세종특별자치시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (26, '00:26:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '1576bfd1-7886-4841-a624-cf5288fda663', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', '대전광역시 센터', '전라남도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (38, '00:44:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'ed6d7748-fd69-46df-81ce-e4539f3964ab', '5a615071-c41d-4208-9309-d5427fbd18fa', '대전광역시 센터', '충청북도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (56, '00:42:00', '00b3aa2f-badc-4a80-b580-2096f464827a', 'cb8d1465-76dc-4989-8ec8-de50c671f0a1', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', '경기 남부 센터', '서울특별시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (80, '01:05:00', '00b3aa2f-badc-4a80-b580-2096f464827a', '6feb89a0-a848-469b-89c8-83b07f966810', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', '경기 남부 센터', '인천광역시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (85, '01:07:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '280139c7-0ebe-4fc7-8520-db16e35fb3e5', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', '대전광역시 센터', '전북특별자치도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (88, '01:42:00', '00b3aa2f-badc-4a80-b580-2096f464827a', '18c228ad-512a-4723-9f43-0249d1268eef', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', '경기 남부 센터', '경기 북부 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (90, '01:04:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'b3b66daf-4092-424d-b1d1-be1fc5be259d', '96dba43d-4d48-428e-9b4d-a225f6cde530', '대전광역시 센터', '충청남도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (94, '01:11:00', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '6bd22abc-8638-479a-9ec5-5af6a8f31432', '01280f59-10de-40b0-8902-49bd8a8fa58d', '대구광역시 센터', '경상남도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (104, '01:10:00', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '9981ef62-4efc-4a9b-b6ff-fd2ffc6ec66e', '783a8813-e909-47eb-a6a1-f901a26330a5', '대구광역시 센터', '경상북도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (109, '01:21:00', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '97539dc2-bc68-4e26-9a9a-4199191f6101', '56a4a600-6f49-49bc-8a12-7b863b61c265', '대구광역시 센터', '울산광역시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (109, '01:29:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'af9e4b0e-35b8-4931-891c-4091f0368e5d', '00b3aa2f-badc-4a80-b580-2096f464827a', '대전광역시 센터', '경기 남부 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (112, '01:18:00', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '7f3ac621-cc24-4181-abfc-c50d398fea03', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', '대구광역시 센터', '부산광역시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (139, '01:37:00', '00b3aa2f-badc-4a80-b580-2096f464827a', '226dfe60-ef61-48a2-b060-dec0ed4f3edc', 'b283b23c-2099-4ced-83dc-410e365e8963', '경기 남부 센터', '강원특별자치도 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (151, '01:42:00', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '99f8fbe5-6a91-4ff9-a39e-ef0314260282', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '대구광역시 센터', '대전광역시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (169, '01:48:00', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', '6e0ff277-e7f0-43d4-8c12-541561665b77', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', '대전광역시 센터', '광주광역시 센터');
INSERT INTO p_hub_route (distance, duration, hub_route_id, source_hub_p_hub_id, destination_hub_p_hub_id, source_hub_name, destination_hub_name) VALUES (240, '02:58:00', '00b3aa2f-badc-4a80-b580-2096f464827a', '1372c28e-c888-4c04-8a91-d8a83dee07e8', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', '경기 남부 센터', '대구광역시 센터');
```

* DeliveryManager 삽입 쿼리
```sql
INSERT INTO p_delivery_manager (
    id, hub_id, role, status, turn, created_at, created_by, updated_at, updated_by
) VALUES 
    ('hub_delivery_manager_1', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_2', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_3', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_4', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_5', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_6', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_7', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_8', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_9', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('hub_delivery_manager_10', '00b3aa2f-badc-4a80-b580-2096f464827a', 'HUB_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin');

```
```sql
INSERT INTO p_delivery_manager (
    id, hub_id, role, status, turn, created_at, created_by, updated_at, updated_by
) VALUES 
    ('c1_delivery_manager_1', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_2', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_3', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_4', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_5', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_6', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_7', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_8', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_9', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c1_delivery_manager_10', '00b3aa2f-badc-4a80-b580-2096f464827a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_1', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_2', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_3', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_4', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_5', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_6', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_7', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_8', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_9', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c2_delivery_manager_10', '0db4de98-11c8-42bb-bd1e-1ff6d5c5aabd', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_1', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_2', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_3', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_4', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_5', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_6', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_7', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_8', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_9', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c3_delivery_manager_10', 'ed0469e2-3640-48a9-a847-aba828f6a8ed', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_1', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_2', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_3', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_4', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_5', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_6', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_7', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_8', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_9', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c4_delivery_manager_10', '0fd1197e-6f3f-4231-b3d8-85e66b443b0f', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_1', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_2', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_3', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_4', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_5', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_6', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_7', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_8', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_9', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c5_delivery_manager_10', 'b283b23c-2099-4ced-83dc-410e365e8963', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_1', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_2', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_3', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_4', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_5', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_6', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_7', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_8', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_9', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c6_delivery_manager_10', 'ee0147aa-42b5-43f1-b944-ecb9b907271a', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_1', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_2', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_3', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_4', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_5', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_6', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_7', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_8', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_9', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c7_delivery_manager_10', '5a615071-c41d-4208-9309-d5427fbd18fa', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_1', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_2', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_3', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_4', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_5', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_6', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_7', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_8', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_9', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c8_delivery_manager_10', '96dba43d-4d48-428e-9b4d-a225f6cde530', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_1', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_2', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_3', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_4', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_5', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_6', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_7', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_8', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_9', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c9_delivery_manager_10', 'fae6f552-6ffd-48ed-bf0b-de5188f35ab7', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_1', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_2', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_3', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_4', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_5', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_6', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_7', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_8', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_9', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c10_delivery_manager_10', '35c22e88-94a9-4aee-ad9b-e62e0db6c8ce', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_1', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_2', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_3', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_4', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_5', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_6', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_7', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_8', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_9', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c11_delivery_manager_10', 'f3142311-7d8a-41ff-8688-8ab3cd674b76', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_1', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_2', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_3', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_4', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_5', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_6', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_7', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_8', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_9', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c12_delivery_manager_10', '5d5512a9-63fb-47e0-a412-34c2c1b937c3', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_1', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_2', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_3', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_4', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_5', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_6', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_7', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_8', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_9', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c13_delivery_manager_10', '4d38dbf8-3cc9-429b-8297-b906bcc90d06', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_1', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_2', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_3', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_4', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_5', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_6', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_7', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_8', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_9', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c14_delivery_manager_10', 'ffb47f8a-fe6a-4825-8b04-8bc0bb9d33f9', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_1', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_2', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_3', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_4', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_5', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_6', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_7', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_8', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_9', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c15_delivery_manager_10', '56a4a600-6f49-49bc-8a12-7b863b61c265', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_1', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_2', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_3', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_4', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_5', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_6', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_7', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_8', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_9', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c16_delivery_manager_10', '783a8813-e909-47eb-a6a1-f901a26330a5', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_1', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 1, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_2', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 2, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_3', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 3, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_4', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 4, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_5', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 5, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_6', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 6, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_7', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 7, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_8', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 8, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_9', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 9, NOW(), 'admin', NOW(), 'admin'),
    ('c17_delivery_manager_10', '01280f59-10de-40b0-8902-49bd8a8fa58d', 'COMPANY_DELIVERY_MANAGER', 'NO_WORK', 10, NOW(), 'admin', NOW(), 'admin');
```
* User 기본 마스터 사용자 삽입 쿼리문
```sql
insert into p_user (
user_id, created_at, created_by, deleted_at, deleted_by, updated_at, updated_by,
is_deleted, password, role, slack_id, user_name
)
values (
'576a82a5-9d53-46df-8303-896e2b3baec2',
'2024-12-17 20:04:10.675117',
'MASTER',
NULL,
NULL,
'2024-12-17 20:04:10.675117',
NULL,
false,
'$2a$10$wuw2S/e6mUrRQ42Tz.VsKOAW3s403Vj94wCV4TQUNEt8S/n00nuDq',
'MASTER',
'Test@naver.com',
'MASTER'
);
```