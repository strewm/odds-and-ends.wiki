# User-facing routes

## Splash Page

If a user visits the site and is not logged in, they will be presented with a page that shows a login form and link to sign up page.

  * `GET /`

If a user visits the site and is logged in, they will be redirected to the photo feed homepage. 

  * `GET /`

## Sign Up

Users will be presented a sign up form.

  * `GET /signup`

## Profile Page

If a user is logged in they will be redirected to the profile page of the user that they clicked on.

  * `GET /:username`

If a user is not logged in they will still be able to view the profile page of a user, but after 30 seconds a modal prompting them to login or signup will appear.

  * `GET /:username`

## Posts

If a user clicks on a specific post they will be redirected to the post's modal. They will also be able to view the comments and users who liked that post.

  * `GET /:username/:postId`

If a user is logged in they will be able to create new posts.

  * `GET /create/select`
  * `GET /create/details`

## Followers and Following 

When a user clicks on the link to view their followers and who they follow, respective modals will appear showing the usernames of accounts that follow the user, and usernames of accounts followed by the user.

  * `GET /:username/followers`
  * `GET /:username/following`