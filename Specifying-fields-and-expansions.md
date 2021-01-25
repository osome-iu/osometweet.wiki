V2 API only returns limited information by default.
To fetch more, you will need to specify the [`fields`](https://developer.twitter.com/en/docs/twitter-api/fields) and [`expansions`](https://developer.twitter.com/en/docs/twitter-api/expansions) parameters in the request.
`osometweet` contains corresponding classes to handle them.
Following are some examples to show you how to this works.

# Case 1: I don't need extra fields or expansions

If the default response is sufficient, just ignore the `fields` and `expansions` parameters and use `OSoMeTweet` as introduced in other examples.
You can find what's returned by default in the official documents.

# Case 2: Just give me everything

If you need everything, follow the example below.

First, you need to initialize the OsomeTweet object like before

```python
import osometweet

# Initialize the OsomeTweet object
bearer_token = "YOUR_TWITTER_BEARER_TOKEN"
oauth2 = osometweet.OAuth2(bearer_token=bearer_token)
ot = osometweet.OsomeTweet(oauth2)
```

Then create a fields object that contains all the fields

```python
# Initialize the fields object
all_fields = osometweet.fields.get_all_avail_fields()
```

Then, for tweet endpoints
```python
# Initialize the expansion object
expansions = osometweet.TweetExpansions()

# make request
ot.tweet_lookup('1348419350370398209', fields=all_fields, expansions=expansions)
```

For user endpoints
```python
# Initialize the expansion object
expansions = osometweet.UserExpansions()

# make request
ot.user_lookup_ids('12', fields=all_fields, expansions=expansions)
```

`fields=all_fields` and `expansions=expansion` work for all the endpoints.
Twitter's API usually doesn't complain about wrong fields passed.
But expansions have be to correctly set.

# Case 3: I need to specify exactly what I need

`OSoMeTweet` provides the flexibility to specify exactly what the API should return.

Let us use the `tweet_lookup` endpoint as an example.
Suppose we are interested in tweet `1212092628029698048`.
In addition to the default tweet data, we also want to know `created_at` and `public_metrics` of it.
This can be achieved by specifying the tweet fields.

Moreover, we want to know more about the author, so we need to expand `author_id`.
Note that by just expanding `author_id`, only `name`, `username`, and `id` of the author will be returned following the default setup.
To access the `created_at` information of the author, we also need to specify the user fields.

First, initialize and specify the tweet fields object
```python
# Initialize the fields object
tweet_fields = osometweet.TweetFields()
# Specify the fields you need explicitly
tweet_fields.fields = ['public_metrics', 'created_at']
```

Then initialize and specify the user fields object
```python
# Initialize the user fields object
user_fields = osometweet.UserFields()
# Specify the fields you need explicitly
user_fields.fields = ['created_at']
```

Let's initialize and specify the expansion object
```python
# Initialize the expansion object
expansions = osometweet.UserExpansions()

# Specify the expansions you need explicitly
expansions.expansions = ["author_id"]
```

Finally, we can make the request

```python
# make request
ot.tweet_lookup(['1212092628029698048'], fields=tweet_fields+user_fields, expansions=expansions)
```

# More on fields

Twitter [supports](https://developer.twitter.com/en/docs/twitter-api/fields) fields for `user`, `tweet`, `media`, `poll`, and `place`.
You can use `UserFields`, `TweetFields`, `MediaFields`, `PollFields`, and `PlaceFields` classes to handle them, respectively.
They only contain the default fields if not specified otherwise.

You can see what optional fields are available by

```python
tweet_fields = osometweet.TweetFields()
print(tweet_fields.optional_fields)
```

You can specify the fields by

```python
tweet_fields.fields = ['public_metrics', 'created_at']
```

After specifying the fields, you can check the status by 

```python
print(tweet_fields.fields)
```

You can add different fields objects up to get an object that contains all the information, and pass it to the API endpoints

```python
tweet_fields = osometweet.TweetFields()
tweet_fields.fields = ['public_metrics', 'created_at']

user_fields = osometweet.UserFields()
user_fields.fields = ['created_at']

sum_of_fields = tweet_fields + user_fields
# OR
sum_of_fields = sum([tweet_fields, user_fields])
```

# More about expansions

Twitter [allows](https://developer.twitter.com/en/docs/twitter-api/expansions) expansions for tweet payload and tweet payload.
You can use `UserExpansions` and `TweetExpansions` to handle them.
They contain all available fields if not specified otherwise.

You can see what expansions are available by 

```python
expansions = osometweet.UserExpansions()
# OR
# expansions = osometweet.TweetExpansions()
print(expansions.avail_expansions)
```

You can specify the expansions by

```python
expansions.expansions = ["author_id"]
```

There are several things worth noting:

- You can only pass UserExpansions objects to user endpoints and TweetExpansions objects to tweet endpoints; the fields don't have this restriction
- If you expand `author_id`, then there is no need to include it in the fields