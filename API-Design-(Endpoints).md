n.b. this is a planning document and may not be accurate. For up-to-date endpoint specifications, see [Swagger API](https://github.com/SE701Team2/Updog/blob/main/backend/README.md#6-api-endpoints)

### Feed

GET /feed
Gets a list of posts of users that the user follows.

### User Authentication

POST /users/authenticate
Used to login to the application.

### User Profile

GET /users/:username
Requires authentication token. Used get to user information such as email address, profile message, username, nickname, profile pic, account creation date, number of followers, number of users that the user is following. Can be used to check the profiles of other users. 

POST /users
Used to create an account. Should generate a new user in the database. To create an account, user details such as username, password, nickname and email must be supplied.

PUT /users
Used to change your username, nickname, profile pic, and other details. Authentication is required.

DELETE /users
Used to delete the account. Authentication is required.

### User Activity

GET /users/:username/follow
Get all the users that are following or are followed by a certain user.

GET /users/:username/activity
Get all user activity, including likes, shares and posts

### User Interaction

POST /users/:username/follow
Used to follow a user. Requires authentication.

DELETE /users/:username/follow
Used to unfollow a user. Requires authentication.

GET /notifications
Get all the notifications for a certain user. Requires authentication.

### Post

GET /posts/:id
Used to get the userID of the poster, as well the text that was posted, the timestamp, number of likes, shares, and comments.

POST /posts
Requires authentication. Allows a user to create a post. Should notify everyone that is currently following that user. Should specify the parent post should the post be a reply/comment.

DELETE /posts/:id
Allows a user to delete a post. Requires authentication

PUT /posts/:id
Allows a user to edit a post’s details. Requires authentication

POST /posts/:id/like
Specify a certain post to react to or like. Can only like or react to a post once. If you react to a post again, then nothing will happen.

DELETE /posts/:id/like
Specify a certain post to unlike. Can only like or react to a post once. If you react to a post again, then nothing will happen.

POST /posts/:id/share
Used to share a post.

DELETE /posts/:id/share
Used to unshare a post.

GET /posts/:id/interactions
displays users who liked and shared a post.




