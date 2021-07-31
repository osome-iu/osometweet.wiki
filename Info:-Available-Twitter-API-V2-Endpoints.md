Please update the below as new endpoints are released.

> **Note**: Twitter has been releasing new endpoints on a rolling basis. As a result, the below list may not include all of _Twitter's_ endpoints, however, all methods available within the `osometweet` packages are checked off.

* [Twitter reference for a complete list of new endpoints](https://developer.twitter.com/en/docs/twitter-api/early-access)
* [Twitter V2 API roadmap](https://trello.com/b/myf7rKwV/twitter-developer-platform-roadmap)

### Tweet Look Up
- [X] Retrieve multiple Tweets with a list of IDs:  `/2/tweets`
* Retrieve a single Tweet with an ID: `/2/tweets/:id`
    * No reason to support this endpoint

### Search
- [x] Recent Search: Return Tweets from the last 7 days that match a search query: `/2/tweets/search/recent`
- [x] Full Archive Search: Return Tweets from any period of time match a search query: `/2/tweets/search/all`

### Timelines
- [x] Return most recent Tweets **composed by** a specified user ID: `/2/users/:id/tweets`
- [x] Returns most recent Tweets **mentioning** a specified user ID: `/2/users/:id/mentions`

### Filtered Stream
- [ ] Add or delete rules from your stream: `/2/tweets/search/stream/rules`
- [ ] Retrieve your stream's rules: `/2/tweets/search/stream/rules`
- [ ] Connect to the stream: `/2/tweets/search/stream`

### Sampled Stream
- [ ] Stream about 1% of all Tweets in real-time: `/2/tweets/sample/stream`

### User Lookup
- [X] Retrieve multiple users with IDs: `/2/users`
* Retrieve a single user with an ID: `/2/users/:id`
    * No reason to support this endpoint
- [X] Retrieve multiple users with usernames: `/2/users/by`
* Retrieve a single user with a usernames: `/2/users/by/username/:username`
    * No reason to support this endpoint

### Follows Endpoint
- [x] Lookup **who a user is following** with their user ID: `/2/users/:id/following`
- [x] Lookup **the followers** of a user with their user ID: `/2/users/:id/followers`
- [ ] Allows a user ID to **follow** another user: `/2/users/:source_user_id/following` (POST)
- [ ] Allows a user ID to **unfollow** another user: `2/users/:source_user_id/following/:target_user_id` (DELETE)

### Tweet Features
* Hide Replies `/2/tweets/:id/hidden`
    * Doesn't seem like we would need this, but I will include it to be comprehensive