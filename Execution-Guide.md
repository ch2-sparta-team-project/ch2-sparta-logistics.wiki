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
* 정상적인 실행을 위해서는 초기 DB 정보가 필요하며 아래는 데이터의 Insert Query 입니다.
* 서비스 사용 용도에 맞게 커스텀하여 사용할 수 있습니다.

* Hub 기본 데이터 17개 삽입 쿼리문
* DeliveryManager 삽입 쿼리
* User 기본 마스터 사용자 삽입 쿼리문