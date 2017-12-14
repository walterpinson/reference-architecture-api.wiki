# Interface Defnition

## Routes
### /api/v1/categories

| Operation | Description
| :--- | :---
| GET | Returns a collection of Categories
| POST | Creates a new Category

### /api/v1/categories/:id

| Operation | Description
| :--- | :---
| DELETE | Removes the category identified by the given :id
| GET | Returns the category identified by the given :id
| PUT | Modifies the category identified by the given :id

### /api/v1/categories/:id/notes

| Operation | Description
| :--- | :---
| GET | Returns all the notes belonging to the given category
| POST | Creates a new note in the given category

### /api/v1/categories/:id/notes/:noteId

| Operation | Description
| :--- | :---
| DELETE | Removes the identified note from the given category
| GET | Returns the identified note

### /api/v1/notes

### /api/v1/notes/:id

### /api/ping

### /api/ping/secure

## Messages
