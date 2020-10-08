# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `questions`
* `GET /api/questions` - returns relevant questions for homepage
* `GET /api/questions/:id` - returns question
* `GET /api/questions_search/` - for the Question Search feature
* `POST /api/questions` - creates a question

### `answers`
* `POST /api/answers` - creates an answer
* `PATCH /api/answers/:id` - edit an answer
* `DELETE /api/answers/:id` - remove an answer