![ER diagram](https://github.com/vitaliibredun/java-filmorate/blob/main/src/main/resources/ER%20diagram.png?raw=true)
___
## Request Types

#### Get all films
```java
SELECT f.*,
       array_agg(g.name_genre) as genre_name,
       array_agg(g.id_genre) as genre_id,
       mpa.name_mpa
FROM films as f
LEFT OUTER JOIN film_genre as fg on f.id = fg.film_id
LEFT OUTER JOIN genre as g on fg.genre_id = g.id_genre
LEFT OUTER JOIN film_mpa as mpa on f.mpa_id = mpa.id
GROUP BY f.id
```
#### Get 5 best films by rates
```java
SELECT f.*,
       array_agg(g.name_genre) as genre_name,
       array_agg(g.id_genre) as genre_id,
       mpa.name_mpa
FROM films as f
LEFT OUTER JOIN films_likes as fl on f.id = fl.film_id
LEFT OUTER JOIN film_genre as fg on f.id = fg.film_id
LEFT OUTER JOIN genre as g on fg.genre_id = g.id_genre
LEFT OUTER JOIN film_mpa as mpa on f.mpa_id = mpa.id
GROUP BY f.id
ORDER BY count(fl.likes_id) DESC
LIMIT 5
```

#### Get all users
```java
SELECT *
FROM users
```

#### Get common friends between 2 users
```java
SELECT friend_id
FROM user_friend
WHERE user_id = {1 USER ID}
INTERSECT
SELECT friend_id
FROM user_friend
WHERE user_id = {2 USER ID}
```

#### Get user's friends
```java
SELECT DISTINCT friend_id
FROM user_friend
WHERE user_id = {USER ID}
```