# Authentication


This api uses JWT (JSON Web Token) Authentication.


In authentication, when user successfully logs in using their
credentials, a JSON Web Token will be returned.
This token must be included in header of all requests where
authentication is required.

## Login

Endpoint to login existing user. If authentication is successfull,
returns a token.

```
curl -X POST 'http://localhost:8080/login' \
-H 'Content-Type: application/json' \
-d '{
"username":"admin",
"password":"admin"
}'
```

Example response:

```
{
    "token": "Bearer eyJh12345",
    "username": "admin"
}
```

## Sign-up

Use this endpoint to create new user. New user is getting "ROLE_USER"
assigned by default. If successful, new user object is returned.

```
curl -X POST 'http://localhost:8080/sign-up' \
-H 'Content-Type: application/json' \
--data-raw '{
"username":"new-user",
"password":"password",
  "email": "user@mail.com",
  "firstName": "Gal",
  "lastName": "Anonim"
}'
```
Example response:
```
{
    "id": 95,
    "username": "new-user",
    "password": "$2a$10$3.rrM33bWNxuSWUdcWPFj.yIqqYMqTv/X49IEZBP77hU8w01VNjFi",
    "email": "user@mail.com",
    "firstName": "Gal",
    "lastName": "Anonim",
    "roles": [
        {
            "id": 38,
            "name": "ROLE_USER"
        }
    ]
}
```

## Set admin

Admin can assing "ROLE_ADMIN" to other user by using following endpoint.

```
curl -X POST 'http://localhost:8080/set-admin/{user_id} \

-H 'Authorization: Bearer <generated token>' \
```
