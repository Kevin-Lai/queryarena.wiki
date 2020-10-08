# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns users
* `GET /api/users/:id` - returns the specified user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `questions`
* `GET /api/questions` - returns relevant questions (filtered by `data`/`params`)
* `GET /api/questions/:id` - returns question
* `POST /api/questions` - creates a question

### `answers`
* `GET /api/answers` - returns relevant answers (filtered by `data`/`params`)
* `GET /api/answers/:id` - returns answer
* `POST /api/answers` - creates an answer
* `PATCH /api/answers/:id` - edit an answer
* `DELETE /api/answers/:id` - remove an answer
