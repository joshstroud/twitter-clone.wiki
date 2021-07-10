## API Endpoints

### users
* ```POST /api/users ``` - sign up
* ```GET /api/users ``` - get short list of all users
* ```GET /api/users/:userId ``` - get user data for specified user
* ```PUT /api/users/:userId ``` - update specified user
* ```GET /api/users/:userId/following ``` - gets following users for specified user
* ```GET /api/users/:userId/followed ``` - gets followed users for specified user


### session
* ```POST /api/session ``` - log in
* ```POST /api/session ``` - log out

### tweets
* ```GET /api/tweets?user_id={:userId}``` - return all tweets for a user
* ```GET /api/tweets/:tweetId``` - return specified tweet data
* ```POST /api/tweets``` - create a tweet
* ```PATCH /api/tweets/:tweetId``` - edit a note
* ```DELETE /api/tweets/:tweetId``` - remove a note
* ```GET /api/tweets/feed?user_id={:userId}``` - return latest tweets from users followed by user with id :userId, used to generate tweet feed
### follows
* ```POST /api/follows``` - create a follow
* ``` DELETE /api/follows/:followId``` - remove a follow