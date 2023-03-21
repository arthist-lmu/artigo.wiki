# Authentication

## Login

## Logout

## Register

```python
import requests

response = requests.post(
    "https://api.artigo.org/auth/registration/",
    data = {
        "username": "username",
        "email": "user@example.com",
        "password1": "password",
        "password2": "password"
    },
)

data = response.json()
```

# Search
