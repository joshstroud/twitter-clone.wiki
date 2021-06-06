## API Endpoints

### users
* ```POST /api/users ``` - sign up
* ```GET /api/users ``` - get short list of all users
* ```GET /api/users/:userId ``` - get user data for specified user
* ```PUT /api/users/:userId ``` - update specified user

### session
* ```POST /api/session ``` - log in
* ```POST /api/session ``` - log out

### tweets
* ```GET /api/tweets?user_id={:userId}``` - return all tweets for a user
* ```GET /api/tweets/:tweetId``` - return specified tweet data
* ```POST /api/tweets``` - create a tweet
* ```PATCH /api/tweets/:tweetId``` - edit a note
* ```DELETE /api/tweets/:tweetId``` - remove a note

### follows
* ```GET /api/follows?user_id={:userId}``` - return all following users for a given user
* ```GET /api/follows?follower_id={:followerId}``` - return all followed users for a given user
* ```POST /api/follows``` - create a follow
* ``` DELETE /api/follows/:follow``` - remove a follow