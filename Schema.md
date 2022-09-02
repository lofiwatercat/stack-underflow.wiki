# Schema
---
## `users`
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | bigint   | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created_at      | date     | not null                  |
| updated_at      | date     | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many questions
* has_many answers
* has_many comments
* has_many votes

## `questions`
| column name | datatype | details                   |
|-------------|----------|---------------------------|
| id          | bigint   | not null, primary key     |
| title       | string   | not null                  |
| body        | string   | not null                  |
| author_id   | bigint   | not null, foreign_key     |
| created_at  | date     | not null                  |
| updated_at  | date     | not null                  |

* index on id, unique: true
* belongs_to author
* has_many answers
* has_many comments
* has_many votes
* has_many tags
* has_many question_tags

## `answers`

| column name | datatype | details                        |
|------------:|----------|--------------------------------|
| id          | bigint   | not null, primary key            |
| author_id     | bigint   | not null, indexed, foreign_key |
| question_id | bigint   | not null, indexed, foreign_key   |
| body        | string   | not null                       |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

* index on id, unique: true
* belongs_to author
* has_many votes

## `comments`
| column name         | datatype | details                                 |
|---------------------|----------|-----------------------------------------|
| id                  | bigint   | not null, primary key                   |
| author_id           | bigint   | not null, indexed, foreign_key          |
| question_id         | bigint   |           indexed, foreign_key                    |
| answer_id           | bigint   |           indexed, foreign_key                    |
| parent_comment _id  | bigint   |           indexed, foreign_key                    |
|body                | string   | not null                                |
| created_at          | date     | not null                                |
| updated_at          | date     | not null                                |

* index on id, unique true
* belongs_to author
* belongs_to question
* belongs_to answer
* belongs_to comment
* has_many votes

## `votes`
| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | bigint   | not null, primary key          |
| user_id     | integer  | not null, indexed, foreign_key |
| question_id | bigint   |           indexed, foreign_key |
| answer_id   | bigint   |           indexed, foreign_key |
| comment_id  | bigint   |           indexed, foreign_key |
| value       | bool     |                                |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

* index on id, unique: true
* belongs_to user
* belongs_to question
* belongs_to answer
* belongs_to comment
* value - true is upvote, false is downvote

## `tags`
| column name | datatype | details                        |
|------------:|----------|--------------------------------|
| id          | bigint   | not null, primary key          |
| name        | bigint   | not null, indexed, foreign_key |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

* index on id, unique: true
* has_many questions
* has_many question_tags

## `question_tags`
| column name | datatype | details                        |
|------------:|----------|--------------------------------|
| id          | bigint   | not null, primary key          |
| question_id | bigint   | not null, indexed, foreign_key |
| tag_id      | bigint   | not null, indexed, foreign_key |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

* index on id, unique: true
* belongs_to question
* belongs_to tag


