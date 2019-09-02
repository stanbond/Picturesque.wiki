## HTML
* GET / StaticPagesController#root

## API Endpoints

### users
* GET /api/users/:id - returns the user information
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### posts
* GET /api/posts - returns relevant posts
* GET /api/posts/:id - returns posts
* POST /api/posts - creates posts
* PATCH /api/posts/:id - edit post
* DELETE /api/posts/:id - remove post
### comments
* GET /api/posts/:post_id/comments - return all post comments
* POST /api/posts/:post_id/comments - post comment
* UPDATE /api/posts/:post_id/comments/:id - edit comment on a post
* DELETE /api/posts/:post_id/comments - delete comment on a post
### likes
* POST /api/likes - like photo/comment
* DELETE /api/likes - unlike photo/comment