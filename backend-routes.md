# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `questions`
* `GET /api/questions` - returns relevant questions and for the Question Search feature
* `GET /api/questions/:id` - returns question
* `POST /api/questions` - creates a question

### `answers`
* `POST /api/answers` - creates an answer
* `PATCH /api/answers/:id` - edit an answer
* `DELETE /api/answers/:id` - remove an answer

Note: answers do not include a `GET` route because we will have these routes render the `api/questions/show.json.jbuilder` view. See [Sample State](sample-state).