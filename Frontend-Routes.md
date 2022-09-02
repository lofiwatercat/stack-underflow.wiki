# Frontend Routes
---
* `/`
  - `QuestionsIndex` (when users are logged in)
* `/login`
  - `SessionForm` (when users are logged out)
* `/signup`
  - `SessionForm` (when users are logged out)
* `/users/:userid`
  - `Profile` (when users are logged in)
* `/questions/new`
  - `QuestionForm`
  - `TagForm`
* `/questions/:id`
  - `QuestionShow`
      - `CommentForm` (conditionally render for both questions and answers
  - `AnswerForm`
  - `QuestionForm` (to edit)