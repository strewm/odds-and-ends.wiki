# 1. Posts
### Create
#### As a user, I can upload an image with a caption.
Acceptance Criteria:
> * Only accessible to users that are logged in.
> * Creation of post requires an image.
> * Upon successful creation, user will be redirected to the photo feed.

### Read
#### As a logged in user, I can see a list of 10+ posts on the home page.
Acceptance Criteria:
> * There should be a nav link to the home page which displays posts.
> * The list of posts should be easy to read and easy differentiate from each other.
> * Each post will display amount of likes and comments on each post.
> * When user is scrolling on the photo feed, the user will see most recent comments and amount of likes on each post.
> * When user clicks on a post, a modal will pop up showing the posts's comments and likes.

### Update
#### As an owner of a post, I should be able to edit any post that belongs to me.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a post should be able to edit a post.
> * Only the owner should have the edit buttons displayed to them.
> * On successful post update, user should be redirected to that user's profile page.
> * Once the post's caption is edited, all users should be able to see that the caption has been edited.

### Delete
#### As an owner of a post, I should be able to delete any posts that belong to me.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the owner of a product should be able to delete a product.
> * Only the owner should have the delete buttons displayed to them.
> * Deleting a product should redirect you to the photo feed.



# 2. Likes
### Create
#### As a logged in user, I should be able to like posts.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Users can only like posts once

### Delete
#### As a logged in user, I should be able to unlike posts.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Users can only unlike posts that they have liked.



# 3. Comments
### Create
#### As a logged in user, I should be able to leave a comment on a post.
Acceptance Criteria:
> * Only available to users who are logged in.
> * After submitting, comment should be appended to post comment list.

### Read
#### As a user, I should be able to see all comments on posts.
Acceptance Criteria:
> * Display all comments in order of date posted.

### Update
#### As a commenter on a post, I should be able to edit my comment.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the edit button on their comment.
> * Once a comment is edited, all users should be able to see that the comment has been edited.

### Delete
#### As a commenter on a post, I should be able to delete my comment.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Only the writer of the comment should see the delete button on their comment.



# 4. Follows/Photo Feed
### Create
#### As a user, I should be add users my followers and following list.
Acceptance Criteria:
> * Only available to users who are logged in.
> * User can follow other users.

### Read
#### As a user, I should be able to see my followers and following list.
Acceptance Criteria:
> * Only available to users who are logged in.
> * Photo feed will only show posts from users that the logged in user is following.
> * On the user's profile page, all logged in users can see who that user's following and follower's list.

### Delete
#### As a user, I should be remove users my followers and following list.
Acceptance Criteria:
> * Only available to users who are logged in.
> * User can unfollow other users.