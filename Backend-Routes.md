# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
## `users`
* `GET /api/users` - this is for searching for other users
* `GET /api/users/:id` - this is for searching for a specific user
* `POST /api/users` - this is for signing up
* `PATCH /api/users/:id` - this is for editing a user's information
## `session`
* `POST /api/session` - this is for logging in
* `DELETE /api/session/:sessionId` - this is for logging out
## `posts`
* `GET /api/posts` - this is for seeing posts from friends
* `GET /api/posts/:postId` - this is for showing the page of a single post
* `POST /api/users` - this is for making a post
* `PATCH /api/posts/:postId` - this is for editing a post
* `DELETE /api/posts/:postId` - this is for deleting a post
## `comments`
* `GET /api/comments` - this is for seeing all comments of the post
* `POST /api/comments` - this is for making a comment
* `PATCH /api/comments/:commentId` - this is for editing a comment
* `DELETE /api/comments/:commentId` - this is for deleting a comment
## `friendships`
* `GET /api/friends` - this is for seeing all of user's friends
* `POST /api/friends/:frienderId` - this is for creating a new friendship
* `DELETE /api/requests/:frienderId` - this is for deleting a friendship
## `friend_requests`
* `POST /api/requests` - this is for sending all friend requests
* `POST /api/requests/:requesterId` - this is for sending a single friend request
* `PATCH /api/requests/:requesterId` - this is for accepting a friend request
* `DELETE /api/requests/:requesterId` - this is for deleting a friend request
## `likes`
* `GET /api/likes` - this is for seeing all likes of the post/comment
* `POST /api/likes` - this is for liking a post/comment
* `DELETE /api/likes/:likeId` - this is for unliking a post/comment