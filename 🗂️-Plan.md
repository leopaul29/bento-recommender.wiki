# 🗂️ Feature Plan (10 hours)

## 🕐 Hours 1–2: Setup + DB + Entities

- Init Spring Boot project (Spring Initializr or from scratch)
- Create PostgreSQL container via Docker Compose
- Define entities: `User`, `Ingredient`, `Bento`, `Preference`
- Configure JPA + Repository

## 🕐 Hours 3–4: CRUD REST API

- `POST /bentos` → create a bento
- `GET /bentos` → list all bentos
- `GET /bentos/{id}` → view details
- `POST /users/{id}/preferences` → define tastes (spices, meat, vegan, etc.)

## 🕐 Hours 5–6: Simple recommendation logic

- Java algorithm (service) based on preferences (filtering by ingredient or type)
- `GET /recommendation?userId=1`

## 🕐 Hours 7–8: Tests + Exceptions + Swagger

- Add Swagger UI (`springdoc-openapi`)
- Unit tests on recommendation service
- Basic error handling (404, 400)

## 🕐 Hours 9–10: Dockerization & Fine-tuning

- Dockerfile for Spring Boot app
- Docker Compose (Spring Boot + PostgreSQL)
- README with build steps + curl API
