_Ces pages peuvent décrire l'architecture, les conventions de codage et les choix techniques de chaque partie._

# Code skeleton

```
bento-recommender/
├── Dockerfile
├── docker-compose.yml
├── mvnw
├── mvnw.cmd
├── pom.xml
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.bento
│   │   │       ├── BentoRecommenderApplication.java
│   │   │       ├── controller
│   │   │       │   └── BentoController.java
│   │   │       ├── entity
│   │   │       │   ├── Bento.java
│   │   │       │   ├── Ingredient.java
│   │   │       │   └── UserPreference.java
│   │   │       ├── repository
│   │   │       │   ├── BentoRepository.java
│   │   │       │   ├── IngredientRepository.java
│   │   │       │   └── UserPreferenceRepository.java
│   │   │       └── service
│   │   │           └── RecommendationService.java
│   │   └── resources
│   │       └── application.yml
│   └── test
│       └── java
│           └── com.example.bento
│               └── BentoRecommenderApplicationTests.java
```
