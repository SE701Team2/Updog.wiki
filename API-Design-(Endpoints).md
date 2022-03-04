### Feed

GET /feed/home-timeline 
Gets a list of tweets that the user follows.

GET /feed/user-timeline 
Gets a list of tweets that the user has recently posted.

GET /feed/trending 
Get a list of the most popular hashtags.
User Authentication

### Users

POST /users/login
Used to login to the application.

POST /users/create
Used to create new user

POST /users/logout
Used to logout of the application.
User Profile

GET /users/:id
Used to user information such as email address, profile message, username, profile pic, account creation date, number of followers, number of users that the user is following. Can be used to check the profiles of other users. 

POST /users/:id
Used to create an account. Should generate a new user in the database. To create an account, user details such as username, password, and maybe things like email must be supplied.

PUT /users/:id
Used to change your username, password, profile pic, and other details. Authentication is required.

DELETE /users/:id
Used to delete the account. Authentication is required.
User Activity

GET /users/:id/following
Get all the users that a user is following.

GET /users/:id/followers
Get all the users that are following a certain user.

GET /users/:id/all-posts
Get all the posts that that particular user has made, includes comments and replies.

GET /users/:id/liked-posts
Get all the posts that that particular user has liked.
User Interaction

POST? /users/:id/toggle-follow
Used to follow/unfollow a user. Requires authentication.

POST? /users/:id/toggle-block
Used to block/unblock a user. Requires authentication.

POST? /users/:id/report
Used to report a user. Requires authentication.

GET /search
Parameters: text used for searching.
Used to search for users and posts.

GET /notifications
Get all the notifications for a certain user. Requires authentication.

POST /subscribe
Allows a user to subscribe to certain #.

### Post

GET /posts/:id
Used to get the userID of the poster, as well the text that was posted, the timestamp, number of likes, retweets, and comments.

POST /posts/create 
Requires authentication. Allows a user to create a post. Should notify everyone that is currently following that user. Should specify the parent post should the post be a reply/comment.

DELETE /posts/:id
Allows a user to delete a post. Requires authentication

PUT /posts/:id
Allows a user to edit a post’s details. Requires authentication

GET /posts/:id/replies
Used to get the posts that are the children of the current post. For example, the child posts of a post will be the comments, and the child posts of a comment will be the replies to the comments.

GET /posts/:id/parent
View parent post.
• Method: GET
• Response payload: array of post representations (can be empty if this is the head/original post)
• Response code: 200 if successful, 404 if post not found

POST? /posts/:id/toggle-react
Specify a certain post to react to or like. Can only like or react to a post once. If you react to a post again, then nothing will happen (error).

POST /posts/:id/report
Specify a certain post to report.

POST /posts/:id/share
Used to share a post.

### **Models**

**User**
* ·       id
* ·       Email (needs to be unique)
* ·       Password
* ·       Username (eg. @name_, needs to be unique)
* ·       ProfilePic (probably would be saved as bytes)
* ·       Bio
* ·       FollowedUsers (array of users followed)
* ·       Followers (array of users who follow this user)
* ·       Posts (posts that are exclusively posted by that user, includes comments)
* ·       Likes (Array of posts liked)
* ·       Shares (Array of shared posts)


**Post**
* ·       id
* ·       Text content
* ·       Author (type: User)
* ·       Parent Post
* ·       Children Posts (array of posts)
* ·       usersLiked (array of users who likes the post)
* ·       usersShared (array of users who shared the post)
* ·       Timestamp of creation
* ·       Attachments 

**Attachment**
* Filetype (string)
* Link to s3 bucket if image is included in a post

### **Things we're not sure about:**

POST? /users/:id/toggle-follow
Used to follow/unfollow a user. Requires authentication.

POST? /users/:id/toggle-block
Used to block/unblock a user. Requires authentication.

POST? /users/:id/report
Used to report a user. Requires authentication.

POST? /posts/:id/toggle-react
Specify a certain post to toggle reaction for.
 



