# API-Routes
This web app uses the following API routes to both dynamically update and redirect the page to create a single-page-app-like feel for the user for specific features.

## Session
* A user can sign up, log in, and log out.
  * `GET session/signup`
  * `POST session/signup`
  * `GET session/login`
  * `POST session/login`
  * `POST session/logout`

## Users
* A logged in user can view their profile page, which displays their user bio and all of the user's posts. The user bio displays username, name, bio, total post count, follower count, and following count without causing a refresh/redirect.
  * `GET /users/:username` (profile)
  * `GET /users/:username/followers` (user followers)
  * `DELETE /users/:username/followers`
  * `GET /users/:username/following` (user following)
  * `DELETE /users/:username/following`

## Posts
* A logged in user can view, add, edit, and delete a post that belongs to or were created by them.
  * `GET /posts/:userId/posts`(Photo Feed)
  * `POST /posts/create` (Create post modal)
  * `PUT /posts/:postId`
  * `DELETE /posts/:postId`

## Comments
* A logged in user may view, add, edit, and delete a comment without causing a refresh/redirect.
  * `GET /comments/:postId`
  * `POST /comments/:postId`
  * `PUT /comments/:commentId`
  * `DELETE /comments/:commentId`

## Likes
* A logged in user may view and delete a like on posts that belong to them or were created by them without causing a refresh/redirect.
  * `GET /posts/:postId/likes`
  * `POST /posts/:postId/likes`
  * `DELETE /posts/:postId/likes/:likeId`

## Follows
* A logged in user may view, add, and delete user following without causing a refresh/redirect.
  * `GET /following/:username` 
  * `POST /following/:username/:targetid`
  * `DELETE /following/:username/:targetid`
