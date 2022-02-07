# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| hashed_password | varchar   | not null              |
| updated_at      | timestamp | not null              |
| created_at      | timestamp | not null              |


# Genres

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_Id     | varchar   | foreign key           |
| name        | varchar   | not null, unique      |
| updated_at  | timestamp | not null              |
| created_at  | timestamp | not null              |


# Albums

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_Id     | integer   | not null, foreign key |
| title       | varchar   | not null              |
| genre_Id    | integer   | not null, foreign key |
| image_url   | varchar   | optional              |
| reviews     | integer   | not null              |
| updated_at  | timestamp | not null              |
| created_at  | timestamp | not null              |

# Tracks
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_Id     | integer   | not null, foreign key |
| album_Id    | integer   | optional, foreign key |
| genre_Id    | integer   | not null, foreign key |
| title       | varchar   | not null              |
| image_url   | varchar   | optional              |
| url         | varchar   | not null              |
| likes       | integer   | not null              |
| downloads   | integr    | optional              |
| updated_at  | timestamp | not null              |
| created_at  | timestamp | not null              |

# Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      | not null              |
| userId      | integer   | not null, foreign key |
| answerId    | integer   | not null, foreign key |
|             |           |                       |

# Likes
| column name | data type | details               |
|-------------|-----------|-----------------------| 
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| answerId    | integer   | foreign key           |
| commentId   | integer   | foreign key           |
| questionId  | integer   | foreign key           |