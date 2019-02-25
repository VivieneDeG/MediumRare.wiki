# Backend Routes

## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
+ `GET /api/users/:id` - Returns user information
+ `POST /api/users` - Sign up user

### `session`
+ `POST /api/session` - Log in user
+ `DELETE /api/session` - Log out user

### `posts`
+ `GET /api/posts` - Returns relevant posts
+ `GET /api/posts/:id` - Returns post
+ `POST /api/posts` - Create new post
+ `PATCH /api/posts/:id` - Edit post
+ `DELETE /api/posts/:id` - Remove post

### `comments`
+ `POST /api/posts/:post_id/comments` - Create new comment
+ `PATCH /api/comments/:id` - Edit comment
+ `DELETE /api/comments/:id` - Remove comment

### `claps`
+ `POST /api/posts/:post_id/claps` - Give claps to a post
+ `DELETE /api/claps/:id` - Remove claps from a post

### `follows`
+ `POST /api/users/:user_id/follows` - Follow a user
+ `DELETE /api/follows/:id`- Unfollow a user