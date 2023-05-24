## HTML
* `GET` `/` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET` `/api/users/:id` - gets user information
* `POST` `/api/users` - creates a new user
* `PATCH` `/api/users` - edits user information
* `DELETE` `/api/users/:id` - (bonus) deletes user

### `session`
* `POST` `/api/session` - sign in user
* `DELETE` `/api/session` - sign out user

### `posts`
* `GET` `/api/posts` - get posts
* `GET` `/api/posts/:id` - gets the post
* `POST` `/api/posts` - creates a new post
* `PATCH` `/api/posts/:id` - edits a post
* `DELETE` `/api/posts/:id` - deletes a post

### `comments`
* `GET` `/api/comments` - get comments
* `POST` `/api/comments` - create a comment
* `PATCH` `/api/comments/:id` - edits a comment
* `DELETE` `/api/comments/:id` - deletes a comment

### `likes`
* `POST` `/api/likes` - create like
* `DELETE` `/api/likes/:id` - unlike

