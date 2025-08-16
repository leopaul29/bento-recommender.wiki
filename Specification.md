## First Specification

### 🧑‍🍳 **User Story – Bento Recommender**

**As someone** interested in Japanese bentos,

**I want** to be able to explore, add, and discover bento ideas based on my preferences,

**in order to** inspire me every day with balanced meals or quick lunches.

---

### 📝 Expected functional details:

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

### 📦 Probable entities to model:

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