# `api/auth`

`POST /login`
*  This route logs a user in.

`GET /logout`
*  This route logs a user out. 

`POST /signup`
*  This route allows a user to sign up for an account.

# `api/users`

`GET /`
*  This route returns a list of all registered users.

`GET /:id`
*  This route returns a single user.

`POST /search`
* This route returns a list of users with usernames matching a portion of the search string.

# `api/posts`

`GET /`
*  This route returns a list of all posts.

`GET /explore`
*  This route returns a list of all posts.

`GET /:id`
*  This route returns a single post.

`POST /`
*  This route uploads a caption and photo (AWS).

`POST /:id/like`
*  This route add a like to a single post.

`POST /:id/comments`
* This route adds a comment to a post.

`PATCH /:id`
*  This route edits a single post's caption.

`DELETE /:id`
*  This route deletes a single post.

`DELETE /comments/:id`
*  This route deletes a single comment on a post.

`DELETE /like/:id`
*  This route deletes a single like on a post. 

`GET /user/:id`
*  This route retrieves all posts made by a single user. 

  
