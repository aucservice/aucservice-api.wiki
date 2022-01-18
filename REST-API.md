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

# Sign in user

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

# Get list of users

## Request sample

```
curl -H "Authorization: Bearer $TOKEN" -X GET $URL/users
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

403 FORBIDDEN:

```
{
    "message": "Login is required"
}
```

400 BAD REQUEST:

```
{
    "message": "Incorrect header"
}
```

400 BAD REQUEST:

```
{
    "message": "Token is not valid"
}
```

400 BAD REQUEST:

```
{
    "message": "Token is expired"
}
```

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

403 FORBIDDEN:

```
{
    "message": "Login is required"
}
```

400 BAD REQUEST:

```
{
    "message": "Incorrect header"
}
```

400 BAD REQUEST:

```
{
    "message": "Token is not valid"
}
```

400 BAD REQUEST:

```
{
    "message": "Token is expired"
}
```
