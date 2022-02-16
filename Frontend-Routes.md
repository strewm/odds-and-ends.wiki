## Splash Page
If a user visits the site and is not logged in, they will be presented with a page that shows a login form and a link to a sign up page.
  * `GET /`

If a user visits the site and is logged in, they will be redirected to the photo feed homepage. 
  * `GET /`


## Sign Up
Users will be presented a sign up form.
  * `GET /signup`


## Profile Page
If a user is logged in they will be redirected to the profile page of the user that they click on.
  * `GET /:username`


## Posts
If a user clicks on a posting they will be redirected to the posting's page. The user will be able to view the scheduled pickups left by other users.
  * `GET /:username/posting/:postId`

If a user is logged in they will be able to create new postings.
  * `GET /create`


## Saved 
When a user clicks on the link to view saved postings, users will be redirected to their profile page.
  * `GET /:username`