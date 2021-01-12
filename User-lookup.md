

Account information can be gathered with two different types of queries:
1. Query **using user ID numbers**  - this is the `id` parameter within `the user.fields` object
2. Query **using the account's `username`**
    * More details on the user object model and `user.fields` parameters can be found [here](https://developer.twitter.com/en/docs/twitter-api/data-dictionary/object-model/user).
> **Note**: A user can change their `username` but they can't change their `user_id` number. As a result, it is recommended that you gather data using `user_id` numbers because they are more reliable.

**We can query Twitter with up to 100 user IDs or usernames per query. Here's what it looks like to pull two user IDs with the `.user_lookup_ids()` method, which requires we pass it a `list` (or `tuple`) of account user IDs.**


### Pull account information with `user_id` numbers - `user_lookup_ids()`
```python
from osometweet import OsomeTweet, OAuth2

# Initialize the OSoMeTweet object
bearer_token = "YOUR_TWITTER_BEARER_TOKEN"
oauth2 = OAuth2(bearer_token=bearer_token)
ot = OsomeTweet(oauth2)

# Set some test IDs (these are Twitter's own accounts)
ids2find = ["2244994945", "6253282"]

# Call the function without these ids
response = ot.user_lookup_ids(user_ids=ids2find)
print(response["data"])
```
which returns a list of dictionaries, where each dictionary contains the requested information for an individual user.
```python
[
    {'id': '2244994945', 'name': 'Twitter Dev', 'username': 'TwitterDev'},
    {'id': '6253282', 'name': 'Twitter API', 'username': 'TwitterAPI'}
]
```

#### Specifying `user.fields`
As you can see, the default parameters included are `id`, `name`, and `username`. However, you can request whatever parameters you want by passing a list into the `user_fields` parameters. So, after initializing the `OsomeTweet` with your Twitter tokens/keys, you can do the following:
```python
# Set some test IDs (these are Twitter's own accounts)
ids2find = ["2244994945", "6253282"]
my_fields = ["created_at", "description"]

# Call the function without these ids
response = ot.user_lookup_ids(user_ids=ids2find, user_fields=my_fields)
print(response["data"])
```
which returns a list of dictionaries, like before, but this time with the fields we requested (as well as the default `name`, `id`, and `username` fields)
```python
[
    {
    'created_at': '2013-12-14T04:35:55.000Z',
	'id': '2244994945',
	'description': 'The voice of the #TwitterDev team and your official source for updates, news, and events, related to the #TwitterAPI.',
	'name': 'Twitter Dev',
	'username': 'TwitterDev'
    },
    {
    'created_at': '2007-05-23T06:01:13.000Z',
	'id': '6253282',
	'description': 'Tweets about changes and service issues. Follow @TwitterDev\xa0for more.',
	'name': 'Twitter API',
	'username': 'TwitterAPI'
    }
]
```




### Pull account information with `username`s - `user_lookup_usernames()`
The process for pulling account information using an account's user names is exactly the same as using `user_id`s except we now use the `user_lookup_usernames()` method and provide usernames. So, **after initializing the `OsomeTweet` with your Twitter tokens/keys**, you can do the following:
```python

# Set some test IDs (these are Twitter's own accounts)
usernames2find = ["TwitterDev", "TwitterAPI"]
my_fields = ["created_at", "description","id"]

# Call the function without these ids
response = ot.user_lookup_usernames(usernames=usernames2find, user_fields=my_fields)
print(response["data"])
```
which returns a list of dictionaries, like before, but this time with the fields we requested
```python
[
    {
    'name': 'Twitter Dev',
	'description': 'The voice of the #TwitterDev team and your official source for updates, news, and events, related to the #TwitterAPI.',
	'username': 'TwitterDev',
	'created_at': '2013-12-14T04:35:55.000Z',
	'id': '2244994945'
    },
    {
    'name': 'Twitter API',
	'description': 'Tweets about changes and service issues. Follow @TwitterDev\xa0for more.',
	'username': 'TwitterAPI',
	'created_at': '2007-05-23T06:01:13.000Z',
	'id': '6253282'
    }
]
```