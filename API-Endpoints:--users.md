# `/users/*` Endpoints
All endpoints having to do with logging in, logging out, and validating existing authentication credentials. Authentication uses JWTs. Successful login attempts will return a JWT which is valid for some time I haven't decided yet. All future requests to the API must be made with this JWT in the request header, formatted as follows:
```
...
Authorization: Token <token-goes-here>
...
```
When loading a JWT from local-storage, make sure to hit `/users/validate` with this token to check if the token is valid and get the user's info. If it isn't valid, send the user back to the login page to try again.

## Possible Endpoints:

* `/users/login`
    * `POST`: Send login info and get user and a JWT
* `/users/validate`
    * `POST`: Send existing JWT to get user info and a new JWT
* `/users/logout`
    * `POST`: Log out and remove JWT validity

## `/users/login`

### POST
> Send user `euid` and `password` to login

#### Request body:
```
{
    euid: "abc1234",
    password: "secret"
}
```

#### Responses:

##### Valid euid and password:
```
{
    "userData": {
        "emails": [
            "HannaFlores@my.unt.edu",
            "Hanna.Flores@unt.edu"
        ],
        "ownerProjectIDs": [],
        "sponsorProjectIDs": [],
        "contributorProjectIDs": [],
        "_id": "603d7038e1c1d844dc7fa2a7",
        "euid": "hcf0018",
        "fname": "Hanna",
        "lname": "Flores",
        "__v": 0
    },
    "token": "gibberish"
}
```