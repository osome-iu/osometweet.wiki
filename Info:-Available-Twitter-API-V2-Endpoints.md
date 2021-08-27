Below is a list of the available Twitter endpoints.  What is supported by `osometweet` is checked off.

> **Note**: Twitter releases new endpoints on a rolling basis. As a result, the below list may not include all of _Twitter's_ endpoints, however, all methods available within the `osometweet` packages are checked off.

**If there is an endpoint that is not supported by `osometweet` that you would like us to support, please open an issue to let us know (or submit a pull request!).**

---

* [Twitter reference for a complete list of new endpoints](https://developer.twitter.com/en/docs/twitter-api/early-access)
* [Twitter V2 API roadmap](https://trello.com/b/myf7rKwV/twitter-developer-platform-roadmap)

### Tweet Look Up
- [X] Retrieve multiple Tweets with a list of IDs:  `/2/tweets` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/lookup/api-reference/get-tweets))
* Retrieve a single Tweet with an ID: `/2/tweets/:id` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/lookup/api-reference/get-tweets-id))
    * No reason to support this endpoint

### Search
- [x] Recent Search: Return Tweets from the last 7 days that match a search query: `/2/tweets/search/recent` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/search/api-reference/get-tweets-search-recent))
- [x] Full Archive Search: Return Tweets from any period of time match a search query: `/2/tweets/search/all` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/search/api-reference/get-tweets-search-all))

### Tweet Counts
- [ ] Recent Counts: Returns the count of Tweets from the last seven days that match a search query: `/2/tweets/counts/recent` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/counts/api-reference/get-tweets-counts-recent))
- [ ] Full Archive Counts: Returns the count of the complete history of public Tweets matching a search query; since the first Tweet was created March 26, 2006: `/2/tweets/counts/all` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/counts/api-reference/get-tweets-counts-all))

### Timelines
- [x] Return most recent Tweets **composed by** a specified user ID: `/2/users/:id/tweets` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/timelines/api-reference/get-users-id-tweets))
- [x] Returns most recent Tweets **mentioning** a specified user ID: `/2/users/:id/mentions` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/timelines/api-reference/get-users-id-mentions))

### Filtered Stream
- [x] Add or delete rules from your stream: `/2/tweets/search/stream/rules` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/api-reference/get-tweets-search-stream-rules))
- [x] Retrieve your stream's rules: `/2/tweets/search/stream/rules` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/api-reference/post-tweets-search-stream-rules))
- [x] Connect to the stream: `/2/tweets/search/stream` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/api-reference/get-tweets-search-stream))

### Sampled Stream
- [x] Stream about 1% of all Tweets in real-time: `/2/tweets/sample/stream` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/sampled-stream/api-reference/get-tweets-sample-stream))

### Retweets
- [ ] Get information about who has Retweeted a Tweet `/2/tweets/:id/retweeted_by` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/retweets/api-reference/get-tweets-id-retweeted_by))
- [ ] Causes the user ID identified in the path parameter to **Retweet** the target Tweet: `/2/users/:id/retweets` (POST) ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/retweets/api-reference/post-users-id-retweets))
- [ ] Allows a user or authenticated user ID to **remove a Retweet** of a Tweet: `/2/users/:id/retweets/:source_tweet_id` (DELETE) ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/retweets/api-reference/post-users-id-retweets))

### Likes
- [ ] Get information about a Tweet’s liking users: `/2/tweets/:id/liking_users`([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/likes/api-reference/get-tweets-id-liking_users))
- [ ] Get information about a user’s liked Tweets: `/2/users/:id/liked_tweets` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/likes/api-reference/get-users-id-liked_tweets))
- [ ] Causes the user ID identified in the path parameter to **Like** the target Tweet: `/2/users/:id/likes` (POST) ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/likes/api-reference/post-users-id-likes))
- [ ] Allows a user or authenticated user ID to **unlike** a Tweet: `/2/users/:id/likes/:tweet_id` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/likes/api-reference/delete-users-id-likes-tweet_id))

### User Lookup
- [X] Retrieve multiple users with IDs: `/2/users` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/lookup/api-reference/get-users))
* Retrieve a single user with an ID: `/2/users/:id` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/lookup/api-reference/get-users-id))
    * No reason to support this endpoint
- [X] Retrieve multiple users with usernames: `/2/users/by` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/lookup/api-reference/get-users-by))
* Retrieve a single user with a usernames: `/2/users/by/username/:username` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/lookup/api-reference/get-users-by-username-username))
    * No reason to support this endpoint

### Follows Endpoint
- [x] Lookup **who a user is following** with their user ID: `/2/users/:id/following` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/follows/api-reference/get-users-id-following))
- [x] Lookup **the followers** of a user with their user ID: `/2/users/:id/followers` ([reference](https://developer.twitter.com/en/docs/twitter-api/users/follows/api-reference/get-users-id-followers))
- [ ] Allows a user ID to **follow** another user: `/2/users/:source_user_id/following` (POST) ([reference](https://developer.twitter.com/en/docs/twitter-api/users/follows/api-reference/post-users-source_user_id-following))
- [ ] Allows a user ID to **unfollow** another user: `2/users/:source_user_id/following/:target_user_id` (DELETE) ([reference](https://developer.twitter.com/en/docs/twitter-api/users/follows/api-reference/delete-users-source_id-following))


### Tweet Features
* Hide Replies `/2/tweets/:id/hidden` ([reference](https://developer.twitter.com/en/docs/twitter-api/tweets/hide-replies/api-reference/put-tweets-id-hidden))
    * Doesn't seem like we would need this, but I will include it to be comprehensive