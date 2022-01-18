Here will be the description of REST API requests

# Get name

## Request sample:

```
$ curl http://$URL
```

## Response sample:

200 OK:

```
{"name": "aucservice"}
```

# Sign in user

## Request sample:

```
$ curl -X GET -H "Content-Type: application/json" -d '{"username": "user", "password": "pass"}' http://$URL/login
```

## Response samples:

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
