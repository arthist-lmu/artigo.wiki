# Authentication

## Login

```python
import requests

response = requests.post(
    "https://api.artigo.org/auth/login/",
    data = {
        "username": "username",
        "email": "user@example.com",
        "password": "password",
    },
)

data = response.json()
```

The token that is returned as `data["key"]` can be utilized in the HTTP header for all subsequent requests.


## Logout

```python
import requests

response = requests.post(
    "https://api.artigo.org/auth/logout/",
    headers = {
        "Authorization": f"Token {data['key']}",
    },
)

data = response.json()
```


## Register

```python
import requests

response = requests.post(
    "https://api.artigo.org/auth/registration/",
    data = {
        "username": "username",
        "email": "user@example.com",
        "password1": "password",
        "password2": "password",
    },
)

data = response.json()
```

The token that is returned as `data["key"]` can be utilized in the HTTP header for all subsequent requests.


# Search
