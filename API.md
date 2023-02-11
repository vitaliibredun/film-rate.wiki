<b> /!\ work in progress. </b>

This page describes the API for the Film rating social media.

# General Information

This API is based on the ideas of the RESTful API.

# Users

## Create a user

**POST** `/users`

- param:
   - email(String): email of a user
   - name(String): name of a user
   - login(String): login of an account
   - birthday(String): birthday of a user
- return:

``` json
{
    "id": 1,
    "email": "user@mail.ru",
    "login": "user_login",
    "name": "User Name",
    "birthday": "1990-01-01",
    "friendsIds": null,
    "friendship": false
}
```

## Add a friend

**PUT** `/{userId}/friends/{friendId}`

- param:
   - userId(String): id of a first user
   - friendId(String): id of a second user
- return
  Status: 200


