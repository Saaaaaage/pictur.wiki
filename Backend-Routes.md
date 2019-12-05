# HTML

* `GET /` `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users/:user_id` - Returns user info for a user
* `POST /api/users` - Register

There's no `GET /api/users` on purpose.  Imgur doesn't allow you to search users.  The only time you want user info is if it comes packaged with posts or comments, and even then all you really want is username.  You only want more info on a user if you click through to their profile from a post or comment.

## `session`
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out

## `posts`
* `GET /api/posts` - Returns relevant posts filtered by user/tags/etc
* `GET /api/post/:id` - Returns a post
* `POST /api/posts` - Creates a post
* `PATCH /api/posts/:id` - Edits a post
* `DELETE /api/posts/:id` - Deletes a post

## `comments`
* `POST /api/posts/:post_id/comments` - Creates a comment
* `DELETE /api/comments/:id` - Deletes a comment

Getting comments comes along with getting posts

## `votes`
* `POST /api/:votable_type/:votable_id/votes` - Register upvote/downvote on post or comment
* `DELETE /api/:votable_type/:votable_id/votes` - Remove upvote/downvote on post or comment

Getting votes comes along with getting posts

## `tags`
* `GET /tags` - Get tags

Global tags cannot be deleted (though they can be added/removed from the DB).  Tag creation happens on the backend.

## `uploads`
* ???

# Uncertainty:
* Viewing a user profile and seeing their posts - should happen through `/users` or `/posts`? Same for tags and comments.
* Can a polymorphic relationship really be used like that in the URL for votes?
* Everything about uploading files