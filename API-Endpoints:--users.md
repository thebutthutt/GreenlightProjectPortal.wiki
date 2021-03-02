# `/users/*` Endpoint Descriptions

## `/users/login`
### POST
> Send user `euid` and `password` to login
Request body:
```
{
    euid: "abc1234",
    password: "secret"
}
```

Responses:
Valid euid and password:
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