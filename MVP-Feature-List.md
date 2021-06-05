This Twitter clone is a social media application that allows users to "tweet" to their followers and read tweets from users they follow. 

Created using full-stack Javascript: React with Redux, Express, and PostgreSQL.

Libraries:
SQL ORM: Sequelize

## New account creation, login, and guest/demo login

* Users can sign up, sign in, log out

* User authentication is implemented with 0Auth Node SDK

* Users can use a demo login to try the site

* Users can't access newsfeed without logging in

## Hosting on AWS Elastic Beanstalk

## Create Tweets 

* Logged in users can post text in a tweet to their followers.

* Full CRUD for tweets: user can create, read, update, and delete tweets.

* _Bonus: User can add hashtags and mentions to the tweet._

* _Bonus: Add likes, replies, and retweets._

* Adequate styling

* Smooth, bug-free navigation

* Adequate and appropriate seeds to demonstrate the feature

## Profile

* Each user has a profile which displays the tweets by the user

* Profile data includes profile photo, handle, description, and follower counts

* Profile feed displays with all tweets of the user.

* Styling, bug-free, with seeds

## Feed

* Logged in users can follow and unfollow users, and see a feed of tweets from users they follow

* Tweet feed shows latest tweets by post date from users that the current user follows

* Smooth scrolling with auto-loading on new tweets

* Styling, bug-free, with seeds

## Production README

## _Bonus: Explore_
* _Logged in users can explore tweets from a variety of unfollowed users_

## _Bonus: Use the Twitter API for additional explore tweets_
* _App hits the Twitter API feed to get recent tweets for the discover section, to create seeds on the fly, which are downloaded from API to app server and populated with 20 most recent tweets from user, when the user follows an account_