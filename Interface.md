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
| DELETE | Removes the Category identified by the given :id
| GET | Returns the Category identified by the given :id
| PUT | Modifies the Category identified by the given :id

### /api/v1/categories/:id/notes

| Operation | Description
| :--- | :---
| GET | Returns all the notes belonging to the given Category
| POST | Creates a new note in the given Category

### /api/v1/categories/:id/notes/:noteId

| Operation | Description
| :--- | :---
| DELETE | Removes the identified note from the given Category
| GET | Returns the identified note

### /api/v1/notes

| Operation | Description
| :--- | :---
| GET | Returns a collection of Notes from the default Category
| POST | Creates a new Note in the default Category

### /api/v1/notes/:id

| Operation | Description
| :--- | :---
| DELETE | Removes the Note identified by the given :id
| GET | Returns the Note identified by the given :id
| PUT | Modifies the Note identified by the given :id

### /api/ping

| Operation | Description
| :--- | :---
| GET | Sends an affirmative response when the API is reachable

### /api/ping/secure

| Operation | Description
| :--- | :---
| GET | Sends an affirmative response when the secure API is reachable

## Messages