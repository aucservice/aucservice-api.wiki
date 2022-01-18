Here will be the description of REST API requests

# Get name

## Request sample

```
$ curl -X GET $URL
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
    "message": "User registered successfully",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InVzZXIzIiwiZXhwIjoxNjQyNjE3NzI4fQ.StruCGDu_ZTGzqVtxMln7h4_yuVD_Q9q1blQyzUeC_o"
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
$ curl -X GET $URL/lot/A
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
$ curl -X GET $URL/lots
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

400 BAD REQUEST (when json is incorrect):

```
{
    "message": "Incorrect header (json is required)"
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

# Place a bid (by current user) on some lot

## Request sample

```
$ curl -H "Authorization: Bearer $T" -H "Content-Type: application/json" -d '{"amount": 1000}' -X PUT $URL/my_bid/A
```

## Response samples

201 CREATED:

```
{
    "lot_id": "A",
    "username": "herman",
    "amount": 1000,
    "timestamp": 1642530143
}
```

409 CONFLICT:

```
{
    "message": "Bid for lot item A by herman already exists"
}
```

400 BAD REQUEST (when json is incorrect):

```
{
    "message": "Incorrect header (json is required)"
}
```

400 BAD REQUEST:

```
{
    "message": "amount must be positive integer"
}
```

See [[login errors|Login-Errors]].

# Get current user's bid on some lot

## Request sample

```
$ curl -H "Authorization: Bearer $T" -X GET $URL/my_bid/A
```

## Response samples

200 OK:

```
{
    "lot_id": "A",
    "username": "herman",
    "amount": 1000,
    "timestamp": 1642530538
}
```

404 NOT FOUND:

```
{
    "message": "Bid for lot A by herman does not exist"
}
```

See [[login errors|Login-Errors]].

# Delete current user's bid on some lot

## Request sample

```
$ curl -H "Authorization: Bearer $T" -X DELETE $URL/my_bid/A
```

## Response samples

204 NO CONTENT

404 NOT FOUND:

```
{
    "message": "Bid for lot A by herman does not exist"
}
```

See [[login errors|Login-Errors]].

# Get bids for all lots

## Request samples

```
$ curl -X GET $URL/bids
```

## Response samples

200 OK:

```
{
    "A": [
        {
            "lot_id": "A",
            "username": "user2",
            "amount": 1000,
            "timestamp": 1642531986
        },
        {
            "lot_id": "A",
            "username": "herman",
            "amount": 1000,
            "timestamp": 1642532158
        }
    ],
    "B": [
        {
            "lot_id": "B",
            "username": "herman",
            "amount": 10,
            "timestamp": 1642532330
        }
    ]
}
```
