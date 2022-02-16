This web application uses the following API routes to both dynamically update and redirect the page for users.

## Session
* A user can sign up, log in, and log out.
  * `GET session/signup`
  * `POST session/signup`
  * `GET session/login`
  * `POST session/login`
  * `POST session/logout`

## Users
* A logged in user can view their profile page (displays their postings and saved postings) and home feed (displays all postings).
  * `GET /users/:username` (profile)
  * `GET /postings/all` (home)

## Postings
* A logged in user can view, create, edit, and delete a posting that belongs to or was created by them.
  * `GET /postings/:userId/postings`
  * `POST /postings/create`
  * `PUT /postings/:postingId`
  * `DELETE /postings/:postingId`

## Pickups
* A logged in user may view, add, edit, and delete a pickup on a posting without causing a refresh/redirect.
  * `GET /pickups/:postId/pickups`
  * `POST /pickups/:postId/pickups`
  * `PUT /pickups/:pickupId`
  * `DELETE /pickups/:pickupId`

## Saved
* A logged in user may view and delete saved postings that belong to them without causing a refresh/redirect.
  * `GET /postings/:postingId/saved`
  * `POST /postings/:postingId/saved`
  * `DELETE /postings/:postingId/saved/:savedId`
