Here will be the description of REST API requests

# Get name

## Request sample

```
$ curl $URL
```

## Response sample

200 OK:

```
{"name": "aucservice"}
```

# Register user

## Request sample

```
$ curl -X POST -H "Content-Type: application/json" -d '{"username": "user", "password": "password"}' $URL/register
```

## Response samples

200 OK:
```
{
    "message": "User registered successfully"
}
```

409 CONFLICT:
```
{
    "message": "User user already exists"
}
```

400 BAD REQUEST:
```
{
    "message": "Password is too short"
}
```

400 BAD REQUEST:
```
{
    "message": "Username is not valid"
}
```

# Sign user in

## Request sample

```
$ curl -X GET -H "Content-Type: application/json" -d '{"username": "user", "password": "pass"}' $URL/login
```

## Response samples

200 OK:

```
{"username": "user", "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InVzZXIiLCJleHAiOjE2NDI1ODM2NTZ9.5U_jK9hHYwLQZ1MHdmxFWORWBdbImYbcjO8PPD37zsc"}
```

401 UNAUTHORIZED:

```
{"message": "Password is incorrect"}
```

404 NOT FOUND:

```
{"message": "User user does not exist"}
```

# Refresh login token

## Request sample

```
$ curl -H "Authorization: Bearer $T" -X GET $URL/refresh
```

## Response samples

200 OK:

```
{
    "username": "user",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InVzZXIiLCJleHAiOjE2NDI1OTk1NDh9.nQiVe4hU9jPcV73zZcnOXdZIVbwlRj-Co02qISNO2sw"
}
```

See [[login errors|Login-Errors]].

# Get list of users

## Request sample

```
curl -H "Authorization: Bearer $T" -X GET $URL/users
```

## Response samples

200 OK:

```
{
    "users": [
        "user",
        "user2"
    ]
}
```

See [[login errors|Login-Errors]].

# Get current user name

## Request sample

```
curl -H "Authorization: Bearer $T" -X GET $URL/whoami
```

## Response samples

200 OK:

```
{
    "username": "herman"
}
```

See [[login errors|Login-Errors]].

# Get lot item

## Request sample

```
$ curl -H "Authorization: Bearer $T" -X GET $URL/lot/A
```

## Response samples

200 OK:

```
{
    "id": "A",
    "title": "test lot",
    "description": "somethingsomething",
    "bidding_end": 1642526636
}
```

404 NOT FOUND:

```
{
    "message": "Lot item A does not exist"
}
```

# Get all lot items

## Request sample

```
$ curl -H "Authorization: Bearer $T" -X GET $URL/lots
```

## Response samples

200 OK:

```
{
    "B": {
        "id": "B",
        "title": "another test lot",
        "image_url": "http://another_image",
        "description": "something else",
        "bidding_end": 1642526747
    },
    "A": {
        "id": "A",
        "title": "test lot",
        "image_url": "http://image",
        "description": "somethingsomething",
        "bidding_end": 1642526903
    }
}
```

# Create/update lot item

## Request sample

```
$ curl -H "Authorization: Bearer $T" -H "Content-Type: application/json" -d '{"title": "test lot", "description": "somethingsomething", "image_url" : "http://image"}' -X PUT $URL/lot/A
```

## Response samples

201 CREATED:

```
{
    "id": "A",
    "title": "test lot",
    "image_url": "http://image",
    "description": "somethingsomething",
    "bidding_end": 1642526903
}
```

409 CONFLICT:

```
{
    "message": "Lot item A already exists"
}
```

See [[login errors|Login-Errors]].

# Delete lot item

## Request sample

```
curl -H "Authorization: Bearer $T" -H "Content-Type: application/json" -X DELETE $URL/lot/A
```

## Response samples

204 NO CONTENT

404 NOT FOUND:

```
{
    "message": "Lot item A does not exist"
}
```

See [[login errors|Login-Errors]].
