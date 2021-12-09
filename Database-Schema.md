# Postgres Database Schema

## `users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| firstName       | string    | not null                  |
| lastName        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| bio             | text      |                           |
| birthdate       | date      | not null                  |
| gender          | string    |                           |
| education       | string    |                           |
| hometown        | string    |                           |
| work            | string    |                           |
| relationship    | string    |                           |
| website         | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true

## `posts`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| post        | text      | not null              |
| userId      | integer   | not null, foreign_key |
| wallId      | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* userId references users
* wallId references users
* index on userId
* index on wallId

## `comments`
| column_name       | data_type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| comment           | text      | not null              |
| userId            | integer   | not null, foreign_key |
| postId            | integer   | not null, foreign_key |
| parentCommentId   | integer   | foreign_key           |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |

* userId references users
* postId references posts
* parentCommentId references comments

## `friend_requests`
| column_name  | data_type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| requesterId  | integer   | not null, foreign key |
| requestedId  | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* index on requesterId, unique: true
* index on requestedId, unique: true
* requesterId references users
* requestedId references users

## `friendships`
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| frienderId  | integer   | not null, foreign key |
| friendedId  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on frienderId
* index on friendedId
* frienderId references users
* friendedId references users

## `likes`
| column_name   | data_type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign_key |
| likeableId    | integer   | not null, foreign_key |
| likeableType  | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* index on userId, unique: true
* index on likeableId, unique: true
* index on likeableType, unique: true
* userId references users
* likeableId references posts or comments
* likeableType references post or comment
* likeableId references posts or comments