# Introduction

The OSoMeTweet project intends to provide a set of tools to help researchers work with the V2 API of Twitter.
The Wiki provides detailed instructions about the tools and will work as an unofficial archive of knowledge people gather through the process.

# `osometweet` package examples

For instructions like how to install the package, see the [README.md](https://github.com/osome-iu/osometweet).

### Authentication

Before you can gather any data from Twitter, you must create an authentication object.
See page [[Authentication]] for instructions on how to create an authentication object and use it to initialize the `OsomeTweet` class.

### Tweet endpoints

Tweet endpoints allow fetching tweets from the API.
Here are the endpoints currently supported by `osometweet`:

- [[Tweet lookup]]

### User endpoints

User endpoints allow fetching user information from the API.
Here are the endpoints currently supported by `osometweet`:

- [[User lookup]]
- [[Follows lookup]]

### Fields & expansions

V2 API by default only returns limited information.
To fetch more, you will need to specify the [`fields`](https://developer.twitter.com/en/docs/twitter-api/fields) and [`expansions`](https://developer.twitter.com/en/docs/twitter-api/expansions) parameters in the requests.
`OSoMeTweet` contains several classes to handle them.
See [[Specifying fields and expansions]] for examples of who to work with them.

### Utility Methods (`osometweet.utils`)

See [[Utility functions]]



> **NOTE**: Methods exists for each object model (tweets, users, etc.)

The full list these methods are as follows:

Return Methods:
* `return_media_fields` - return a list of all **media** object fields.
* `return_place_fields` - return a list of all **place** object fields.
* `return_poll_fields` - return a list of all **poll** object fields.
* `return_tweet_fields` - return a list of all **tweet** object fields.
* `return_user_fields` - return a list of all **user** object fields.

Show Methods:
* `show_media_fields` - print a list of all **media** object fields, and a link to the reference page on developer.twitter.com.
* `show_place_fields` - print and list of all **place** object fields, and a link to the reference page on developer.twitter.com.
* `show_poll_fields` - print and list of all **poll** object fields, and a link to the reference page on developer.twitter.com.
* `show_tweet_fields` - print and list of all **tweet** object fields, and a link to the reference page on developer.twitter.com.
* `show_user_fields` - print and list of all **user** object fields, and a link to the reference page on developer.twitter.com.

Returning a list:
```python
from osometweet.utils import ObjectFields as o_fields

# Return a list of all available tweet object fields
all_tweet_object_fields = o_fields.return_tweet_fields()
print(all_tweet_object_fields)
```
which prints
```python
['attachments', 'author_id', 'context_annotations', 'conversation_id', 'created_at', 'entities', 'geo', 'id', 'in_reply_to_user_id', 'lang', 'non_public_metrics', 'organic_metrics', 'possiby_sensitive', 'promoted_metrics', 'public_metrics', 'referenced_tweets', 'reply_settings', 'source', 'text', 'withheld']
```
If you want to query Twitter for all tweet object parameters, you can use this method to create a list of all parameters, and feed that list into whatever method you are utilizing.

Perhaps you don't want all fields, but are not sure which ones you want. Or perhaps you just want to double check something about one of the object field parameters. In that case, the `show_object_fields` methods come in handy.

For example
```python
from osometweet.utils import ObjectFields as o_fields

# This automatically prints all available fields as well as a reference link
# to learn more about each field.
o_fields.show_tweet_fields()
```
which prints (no print function necessary)
```python
Twitter V2 Available Tweet Fields:
-attachments
-author_id
-context_annotations
-conversation_id
-created_at
-entities
-geo
-id
-in_reply_to_user_id
-lang
-non_public_metrics
-organic_metrics
-possiby_sensitive
-promoted_metrics
-public_metrics
-referenced_tweets
-reply_settings
-source
-text
-withheld
-Reference: https://developer.twitter.com/en/docs/twitter-api/data-dictionary/object-model/tweet
```

The exact same procedure can be utilized for all of the methods listed [here](#o_utilsobjectfields).





# Official documentations

- [[Twitter API v2 Sample Code]]
- [[HTTP Status Codes and Errors]]
- [[Twitter API V2 Endpoints]]
- [[Fields and Expansions]]