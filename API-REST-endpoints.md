# Authentication

## /auth

It used to retrieve an `access_token` to access protected items, renew `access_token` and remove permissions. The `access_token` is a Json Web Token.

### Obtain an access token

**Request type: POST**

Parameters

```
{
    username: 'test',
    password: 'test',
    grant_type: 'password' // optional, it's the default
}
```

If user is validate return return the JWT, the time to expire and the refresh_token useful to renew the JWT

```
{
    "api": "auth",
    "data": {
        "access_token": "eyJ0eXAi.....",
        "expires_in": 600,
        "refresh_token": "51a3f718e7abc712e421f64ea497a323aea4e76f"
        },
    "method": "post",
    "params": [ ],
    "url": "api/auth"
}
```

Once you received the access token you have to use it in every request that require authentication. It can be used in HTTP header 

```
Authorization: Bearer eyJ0eXAi.....
``` 

or as query url ```/api/endpoint?access_token=eyJ0eXAi.....```

### Renew the access token

If the access token was expired you need to generate a new one started by refresh token.

**Request type: POST**

Parameters

```
{
    grant_type: "refresh_token",
    refresh_token: "51a3f718e7abc712e421f64ea497a323aea4e76f"
}
```

If refresh token is valid it returns the new access token

```
{
    "api": "auth",
    "data": {
        "access_token": "rftJasd3.....",
        "expires_in": 600,
        "refresh_token": "51a3f718e7abc712e421f64ea497a323aea4e76f"
        },
    "method": "post",
    "params": [ ],
    "url": "api/auth"
}
```