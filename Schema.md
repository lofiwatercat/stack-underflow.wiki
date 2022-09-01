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
* has_many comments
* has_many votes

## `answers`

| column name | datatype | details                        |
|------------:|----------|--------------------------------|
| id          | bigint   | not null, primary key            |
| question_id | bigint   | not null, indexed, foreign_key   |
| author_id     | bigint   | not null, indexed, foreign_key |
| body        | string   | not null                       |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

## `comments`
| column name         | datatype | details                                 |
|---------------------|----------|-----------------------------------------|
| id                  | bigint   | not null, primary key                   |
| body                | string   | not null                                |
| author_id           | bigint   | not null, indexed, foreign_key          |
| parent_comment_id   | bigint   | not null, indexed, foreign_key          |
| created_at          | date     | not null                                |
| updated_at          | date     | not null                                |

* index on id, unique true
* belongs_to author
* belongs_to question
* belongs_to parent_comment
* has_many votes

## `votes`
| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | bigint  | not null, primary key          |
| parent_id   | string   | not null, indexed, foreign_key |
| user_id     | integer  | not null, indexed, foreign_key |
| created_at  | date     | not null                       |
| updated_at  | date     | not null                       |

* index on id, unique true
* index on parent_id, unique true
* belongs_to question
* belongs_to user
* belongs_to comment
