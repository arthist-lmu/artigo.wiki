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

user = response.json()
```

The token that is returned as `user["key"]` can be utilized in the HTTP header for all subsequent requests.


## Logout

For authorisation, please utilize the token that is returned by `user["key"]` during registration or login.

```python
import requests

response = requests.post(
    "https://api.artigo.org/auth/logout/",
    headers = {
        "Authorization": f"Token {user['key']}",
    },
)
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

user = response.json()
```

The token that is returned as `user["key"]` can be utilized in the HTTP header for all subsequent requests.


# Search

For authorisation, please utilize the token that is returned by `user["key"]` during registration or login.

Longer lasting queries return a `job_id` that can be utilized in subsequent queries to receive status updates:

```python
import time
import requests

response = requests.post(
    "https://api.artigo.org/search/",
    json = {
        "params": {
            "query": [
                {
                    "name": "tags",
                    "value": "cloud",
                    "flag": "must",
                },
            ],
        },
    },
    headers = {
        "Authorization": f"Token {user['key']}",
    }
)

data = response.json()
job_id = data.get("job_id")

if job_id:
    done = False
    
    while not done:
        response = requests.post(
            "https://api.artigo.org/search/",
            json = {
                "params": {
                    "job_id": job_id,
                },
            },
            headers = {
                "Authorization": f"Token {user['key']}",
            }
        )
        
        data = response.json()
        
        if not data.get("job_id"):
            done = True
        else:
            time.sleep(5)
            
print(data)
```

See https://api.artigo.org/schema/redoc/#tag/search for a list of all query parameters.