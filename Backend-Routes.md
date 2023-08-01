## HTML
* `GET` `/` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET` `/api/users/:id` - get user information
* `GET` `/api/users/:id/fetch_user_connections` - get a user's connections
* `POST` `/api/users` - create a new user
* `PATCH` `/api/users/:id` - edit user information
* `GET` `/api/users/search` - search a user

### `session`
* `POST` `/api/session` - sign in user
* `DELETE` `/api/session` - sign out user

### `posts`
* `GET` `/api/posts` - get posts
* `GET` `/api/posts/:id` - gets the post
* `POST` `/api/posts` - create a new post
* `PATCH` `/api/posts/:id` - edit a post
* `DELETE` `/api/posts/:id` - delete a post

* `POST` `/api/posts/:post_id/comments` - create a comment on a post
* `PATCH` `/api/posts/:post_id/comments/:id` - edit a comment
* `POST` `/api/posts/:post_id/comments/:id` - delete a comment

* `POST` `/api/posts/:post_id/likes` - like a post
* `POST` `/api/posts/:post_id/likes/:id` - unlike a post

### `connections`
* `GET` `/api/connections` - get connections
* `POST` `/api/connections` - create a connection request
* `PATCH` `/api/connections/:id` - ignore/accept a connection request

### `experiences`
* `GET` `/api/experiences` - get experiences
* `POST` `/api/experiences` - create an experience
* `PATCH` `/api/experiences/:id` - edit an experience
* `DELETE` `/api/experiences/:id` - delete an experience