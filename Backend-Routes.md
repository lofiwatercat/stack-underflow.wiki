# Backend Routes
---
## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the users information
* `POST /api/users` - sign up the user

### `session`
* `POST /api/session` - log in the user
* `DELETE /api/session` - log out the user

### `questions`
* `GET /api/questions` - returns the questions
* `GET /api/questions/:id` - returns the specified question
* `POST /api/questions` - creates the question
* `PATCH /api/questions/:id` - edit the question
* `DELETE /api/questions/:id` - delete the question

### `answers`
* `get /api/`