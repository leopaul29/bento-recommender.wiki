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

## 🐳 Intro to Docker for you

Docker allows you to **launch your app and database in an isolated**, reproducible environment.

**You don't need to install PostgreSQL locally.**

- `Dockerfile`: defines how to build and launch your app.
- `docker-compose.yml`: launches all services together.

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)