# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - return current user profile

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `topics`
+ `GET /api/topics` - returns all topics and top posts
+ `GET /api/topics/:id` - returns topic and top posts

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by data/params)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - delete a post

### `comments`
+ `GET /api/posts/:id/comments` - returns comments of post
+ `POST /api/posts/:id/comments` - creates a comment under post (nested comment will have parent post id in data)
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - delete a comment

<!-- Use current user to post and delete -->
### `votes`
+ `POST /api/posts/:id/upvote` - vote a post
+ `POST /api/comments/:id/upvote` - vote a comment
+ `DELETE /api/posts/:id/unvote` - remove vote
+ `DELETE /api/comments/:id/unvote` - remove vote

### `bookmarks`
+ `POST /api/topics/:id/bookmark` - bookmark a topic
+ `POST /api/posts/:id/bookmark` - bookmark a post
+ `DELETE /api/topics/:id/unbookmark` - unbookmark a topic
+ `DELETE /api/posts/:id/unbookmark` - unbookmark a post