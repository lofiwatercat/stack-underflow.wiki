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
* `GET /api/answers` - returns the answers
* `GET /api/answers/:id` - returns the specified answer
* `POST /api/answers` - creates the answer
* `PATCH /api/answers/:id` - edit the answer
* `DELETE /api/answers/:id` - delete the answer

### `comments`
* `GET /api/comments` - returns the comments
* `GET /api/comments/:id` - returns the specified comment
* `POST /api/comments` - creates the comment
* `PATCH /api/comments/:id` - edit the comment
* `DELETE /api/comments/:id` - delete the comment

### `votes`
* `POST /api/votes` - creates the vote (upvote)
* `DELETE /api/votes` - delete the vote (downvote)