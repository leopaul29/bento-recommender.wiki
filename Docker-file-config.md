# 🐳 Intro to Docker for you

Docker allows you to **launch your app and database in an isolated**, reproducible environment.

**You don't need to install PostgreSQL locally.**

- `Dockerfile`: defines how to build and launch your app.
- `docker-compose.yml`: launches all services together.

## 🚢 Docker explanation:

- The `Dockerfile` builds your Java application in a container.
- `docker-compose.yml` orchestrates your app + PostgreSQL (or Redis if needed).
- You can start the entire app with: `docker-compose up --build`.

---

## ⚓ Links
* https://medium.com/@asuarezaceves/initializing-a-postgresql-database-with-a-dataset-using-docker-compose-a-step-by-step-guide-3feebd5b1545
* https://thedbadmin.com/blog/postgresql-docker-compose-guide
* https://dev.to/geoff89/how-to-deploy-postgresql-with-docker-and-docker-compose-3lj3

---

## 📂 docker-compose.yml

```
version: "3.8"
services:
  postgres:
    image: postgres:14-alpine
    container_name: postgres
    restart: always
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    ports:
      - "5432:5432"
    volumes:
      - db:/var/lib/postgresql/data
    networks:
      - backend

  app:
    build:
      context: target/generated-sources/annotations
      dockerfile: Dockerfile
    container_name: bento-app
    ports:
      - "8080:8080"
    depends_on:
      - postgres
    networks:
      - backend

volumes:
  db:

networks:
  backend:

```
---
## 📂 application.properties
```
spring.datasource.url=jdbc:postgresql://localhost:5432/bento_db
spring.datasource.username=${POSTGRES_USER}
spring.datasource.password=${POSTGRES_PASSWORD}

spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=create-drop

logging.level.org.hibernate.SQL=DEBUG

```
---
## 📂 Dockerfile 
```
FROM openjdk:17-jdk-alpine
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```
---
## 🚀 Compilation and run
```
./mvnw clean package -DskipTests
docker-compose up --build
```