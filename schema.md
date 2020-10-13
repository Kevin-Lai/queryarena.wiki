# Postgres Database Schema
## `users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null              |
| `email`           | string    | not null              |
| `first_name`           | string    | not null              |
| `last_name`           | string    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `questions`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `body` | string    | not null              |
| `user_id`   | integer    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `user_id` references `users`
* index on `user_id`

## `answers`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `body` | string    | not null              |
| `user_id`   | integer    | not null              |
| `question_id`   | integer    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `user_id` references `users`
* `question_id` references `questions`
* index on `[:user_id, :question_id], unique: true`

## `comments`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `body` | string    | not null              |
| `user_id`   | integer    | not null              |
| `answer_id`   | integer    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `user_id` references `users`
* `answer_id` references `answers`
* index on `[:user_id, :answer_id], unique: true`

## `tags`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `body` | string    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `tags_on_questions`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `tag_id` | integer    | not null              |
| `question_id` | integer    | not null              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `tag_id` references `tags`
* `question_id` references `questions`
* index on `[:tag_id, :question_id], unique: true`
