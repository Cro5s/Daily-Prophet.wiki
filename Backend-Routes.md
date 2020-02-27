# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of the displayed story for User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `stories`
* `GET /api/stories` - returns relevant stories (filtered by `data`/`params`)
* `GET /api/stories/:id` - returns specific story
* `POST /api/posts` - create a new story
* `PATCH /api/posts/:id` - edit a specific story
* `DELETE /api/posts/:id` - remove specific a story
### `responses`
* `POST /api/stories/:story_id/responses` - create a new response
* `PATCH /api/responses/:id` - edit a specific response
* `DELETE /api/responses/:id` - remove a specific response
### `claps`
* `POST /api/stories/:story_id/claps` - give a clap to a specific story
* `DELETE /api/claps/:id` - remove a specific clap from a story
### `follows`
* `POST /api/users/:user_id/follows` - follow a specific user
* `DELETE /api/follows/:id` - unfollow a user