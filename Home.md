# Welcome to the bento-recommender wiki!


## Usefull Links

* https://mapstruct.org/documentation/stable/reference/html/index.html#mapping-composition
* https://www.baeldung.com/
* https://medium.com/javarevisited/how-i-finally-understood-docker-and-kubernetes-5debb13cacfe

## 🍱 Bento Recommender – 10-hour plan & Docker skeleton + Spring Boot

---

### 🧠 Objective

A Spring Boot REST API that allows you to:

- Create bento menus (name, ingredients, calories, etc.)
- Filter/recommend a menu based on preferences
- Store data in a database (PostgreSQL)
- Deploy locally via Docker

---

## 🧩 Selected stack

| Tech | Reason |
| --- | --- |
| Spring Boot | Fast backend development |
| Spring Data JPA | Simple ORM with PostgreSQL |
| PostgreSQL | Relational, easy to dockerize |
| Docker Compose | To link app + DB |
| Maven | Build tool |
| Spring Security (optional) | To add a simple user token |

---

## 🗂️ Feature Plan (10 hours)

### 🕐 Hours 1–2: Setup + DB + Entities

- Init Spring Boot project (Spring Initializr or from scratch)
- Create PostgreSQL container via Docker Compose
- Define entities: `User`, `Ingredient`, `Bento`, `Preference`
- Configure JPA + Repository

### 🕐 Hours 3–4: CRUD REST API

- `POST /bentos` → create a bento
- `GET /bentos` → list all bentos
- `GET /bentos/{id}` → view details
- `POST /users/{id}/preferences` → define tastes (spices, meat, vegan, etc.)

### 🕐 Hours 5–6: Simple recommendation logic

- Java algorithm (service) based on preferences (filtering by ingredient or type)
- `GET /recommendation?userId=1`

### 🕐 Hours 7–8: Tests + Exceptions + Swagger

- Add Swagger UI (`springdoc-openapi`)
- Unit tests on recommendation service
- Basic error handling (404, 400)



### 🕐 Hours 9–10: Dockerization & Fine-tuning

- Dockerfile for Spring Boot app
- Docker Compose (Spring Boot + PostgreSQL)
- README with build steps + curl API

---

## 📦 Spring Boot + Docker skeleton

I will generate for you:

1. A Spring Boot project with basic structure (controllers, entities, service)
2. A `Dockerfile` for the application
3. A `docker-compose.yml` that launches:
- Spring Boot App (port 8080)
- PostgreSQL DB (port 5432)

---

## 🐳 Intro to Docker for you

Docker allows you to **launch your app and database in an isolated**, reproducible environment.

**You don't need to install PostgreSQL locally.**

- `Dockerfile`: defines how to build and launch your app.
- `docker-compose.yml`: launches all services together.

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)