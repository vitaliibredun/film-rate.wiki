<b> /!\ work in progress. </b>

This page describes some of the API for the Film rating social media.

# General Information

This API is based on the ideas of the RESTful API.

# Users

## Add a user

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

## List of common friends

**GET** `/{userId}/friends/common/{otherId}`

- param:
   - userId(String): id of a first user
   - otherId(String): id of a second user
- return:

``` json
[
 {
    "id": 3,
    "email": "user@mail.ru",
    "login": "user_login",
    "name": "User Name",
    "birthday": "1990-01-01",
    "friendsIds": null,
    "friendship": false
 }
]
```

# Films

## Add a film

**POST** `/films`

- param:
   - name(String): name of a film
   - description(String): description of a film
   - releaseDate(String): releaseDate of a film
   - duration(Integer): duration of a film
- return:

``` json
{
    "id": 1,
    "name": "Some name of the film",
    "description": "Some description of the film",
    "releaseDate": "1994-05-12",
    "duration": 120,
    "likes": null,
    "genres": null,
    "directors": null,
    "mpa": {
        "id": 1,
        "name": "Name of the MPA"
    }
}
```

## Show films by rating

**GET** `/popular`

- param:
   - count(Integer): limit of the film's list(defaultValue = "10", required = false)
- return:

``` json
[
 {
    "id": 1,
    "name": "Some name of the film",
    "description": "Some description of the film",
    "releaseDate": "1994-05-12",
    "duration": 120,
    "likes": null,
    "genres": {
        "id": 2,
        "name": "Name of the genre",
    }
    "directors": null,
    "mpa": {
        "id": 1,
        "name": "Name of the MPA"
    }
 },
 {
    "id": 3,
    "name": "Some name of the film",
    "description": "Some description of the film",
    "releaseDate": "2002-04-10",
    "duration": 140,
    "likes": null,
    "genres": {
        "id": 4,
        "name": "Name of the genre",
    }
    "directors": {
        "id": 2,
        "name": "Name of the director",
    }
    "mpa": {
        "id": 5,
        "name": "Name of the MPA"
    }
 }
]
```