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

---

## 🧑‍🍳 **User Story – Bento Recommender**

**As someone** interested in Japanese bentos,

**I want** to be able to explore, add, and discover bento ideas based on my preferences,

**in order to** inspire me every day with balanced meals or quick lunches.

---

## 📝 Expected functional details:

1. **Create a bento**
    
    The user can add a bento with a name, description, list of ingredients, and tags (e.g., vegetarian, quick, cold, etc.).

2. **List all bentos**
    
    The user can view all bentos available in the database.
    
3. **Filter bentos**
    
    They can search for bentos by ingredient or tag.

4. **Receive a random recommendation**
    
    Users can press a “Surprise me!” button to get a randomly recommended bento.
    
5. *(later)* **Rate or like a favorite bento** *(optional if you want to take it further)*

---

## 📦 Probable entities to model:

- `Bento`
- id (Long)
- name (String)
- description (String)
    - calorie (int)
- tags (Set)
- ingredients (Set)
- `Ingredient`
- id (Long)
- name (String)
- `Tag`
- id (Long)
- name (String) *(e.g., vegan, spicy, quick)*

Possibility of using a many-to-many relationship between Bento and Ingredient, and between Bento and Tag.

