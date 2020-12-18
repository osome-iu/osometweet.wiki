There are two types of authentication methods to get data from Twitter's V2 endpoints and (at least) two different ways we can write the code to get authorization. See below for code examples. 

Note: Some endpoints can only be accessed with the bearer token method and some can be accessed with both. However, depending on which endpoint you are using, sometimes it is better to use on method versus the other.
* Include link to wiki page which breaks this down (once complete) here -->:

# 1. OAuth 1.0a (per-set of **user** access token)
* [Twitter Reference](https://developer.twitter.com/en/docs/authentication/oauth-1-0a)

```python
import requests_oauthlib
OAuth1Session = requests_oauthlib.OAuth1Session

def auth(consumer_key: str, consumer_secret: str, access_token: str, access_token_secret: str) -> requests_oauthlib.oauth1_session.OAuth1Session:
    """A function for creating an OAuth 1.0a object using Twitter access credentials.
    Twitter Reference: https://developer.twitter.com/en/docs/authentication/oauth-1-0a

    :param consumer_key (str) : Specific to the individual user. A.K.A. App Key and API Key 
    :param consumer_secret (str) : Specific to the individual user. A.K.A. App Key Secret and API Secret Key
    :param access_token (str) : Specific to the individual user. 
    :param access_token_secret (str) : Specific to the individual user. 
    
    :returns oauth (requests_oauthlib.oauth1_session.OAuth1Session) :  OAuth 1.0a object

    :raises TypeError
    """

    if all([isinstance(consumer_key, str), isinstance(consumer_secret, str), \
        isinstance(access_token, str), isinstance(access_token_secret, str)]):

        oauth = OAuth1Session(
            consumer_key,
            client_secret=consumer_secret,
            resource_owner_key=access_token,
            resource_owner_secret=access_token_secret
        )
        return oauth
    else:
        raise TypeError("All paramters must be strings.")
```
With the `oauth` object, you can make `GET` calls in the following way:
```python
response = oauth.get("https://api.twitter.com/2/{endpoint}", params=params)
```
where `{endpoint}` would be replaced with the endpoint you would like to access.

#### The above method uses the `requests_oauthlib` package for simplicity. However, we could also just use requests package. Below is an instance of that approach for OAuth 2.0 Bearer Token authorization.

# 2. OAuth 2.0 Bearer Token (per-developer App)
* [Twitter Reference](https://developer.twitter.com/en/docs/authentication/oauth-2-0)

```python
import requests

def create_headers(bearer_token: str) -> dict:
    """A function for creating the header to a requests.post() or requets.get() method
    so that you may to retrieve data from Twitter.
    - Twitter Reference: https://developer.twitter.com/en/docs/authentication/oauth-2-0

    :param bearer_token (str) : App specific access token.
    
    :returns oauth (dict) :  A dictionary to be passed into 
    a requests.get() or requests.post() method

    :raises TypeError
    """
    if isinstance(bearer_token, str):
        headers = {"Authorization": f"Bearer {bearer_token}"}
        return headers
    else:
        raise TypeError("Invalid type for parameter `bearer_token` - must be a string.")
```

With the `headers` object you can then  pass it into the below methods to interact with Twitter's API endpoints.

```python
def get_method(header: dict, payload: dict, endpoint: str):
    """A generic GET function utilizing the bearer_token from create_headers()

    :param header (dict) : The authorization header created with `created_headers()`
    :param payload (dict) : A payload dictinoary indicating the parameters of interest
    :param endpoint (string) : The specific Twitter endpoint to access

    :return response.json()

    :raises TypeError
    """

    if isinstance(header, dict) == False:
        raise TypeError("Invalid type for parameter `header` - must be a dictionary.")

	elif isinstance(payload, dict) == False:
        raise TypeError("Invalid type for parameter `payload` - must be a dictionary.")

	elif isinstance(endpoint, str) == False:
        raise TypeError("Invalid type for parameter `endpoint` - must be a string.")

    else:
        response = requests.get(
            url = f"https://api.twitter.com/2/{endpoint}", 
            headers = headers,
            params= parameters
        )
        return response.json()

def post_method(header: dict, payload: dict, endpoint: str):
    """A generic POST function utilizing the bearer_token from create_headers()

    :param header (dict) : The authorization header created with `created_headers()`
    :param payload (dict) : A payload dictinoary indicating the parameters of interest
    :param endpoint (string) : The specific Twitter endpoint to access

    :return response.json()

    :raises TypeError
    """

    if isinstance(header, dict) == False:
        raise TypeError("Invalid type for parameter `header` - must be a dictionary.")

	elif isinstance(payload, dict) == False:
        raise TypeError("Invalid type for parameter `payload` - must be a dictionary.")

	elif isinstance(endpoint, str) == False:
        raise TypeError("Invalid type for parameter `endpoint` - must be a string.")

    else:
        response = requests.post(
            url = f"https://api.twitter.com/2/{endpoint}", 
            headers = headers,
            params= parameters
        )
        return response.json()
```

