# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ has_many reservations, (references reservation)
+ has_many favorites, (references favorite)
+ has_many restaurants, (through favorites)
  
## `restaurant`
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `owner_id`      | integer       | not null, foreign key|
| `name`          | string        | not null, indexed    |
| `address`       | string        | not null             |
| `star`          | integer       | not null             |
| `city`          | string        | not null             |
| `state`         | string        | not null             |
| `zipcode`       | string        | not null             |
| `phone_number`         | string        | not null      |
| `open_time`     | string        | not null             |
| `close_time`    | string        | not null             |
| `cuisine`       | string        | not null             |
| `description `  | string        | optional             |
| `logo`          | string        | not null             |

+ has_many reservations, (references reservation)
+ has_many reviews
+ logo: ensure_logo method to set a default logo
  
## `reservation`
| Column Name   | Data Type     |        Requires      |
| :-------------|:------------- | :--------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key|
| `restaurant_id` | string        | not null, indexed    |
| `time`          | string        | not null             |
| `date`          | string        | not null             |
| `seats`         | integer       | not null             |
+ belong_to user, (references user)
+ belong_to restaurant, (references restaurant)

## `favorite`
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key|
| `restaurant_id` | integer       | not null, foreign key|

## `review`
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key|
| `restaurant_id` | integer       | not null             |
| `rating`        | integer       | not null, include:[1,2,3,4,5] |
| `comment`       | text          | optional           |
+ belongs_to restaurant, (references restaurant)
+ belongs_to user, (references user)


* cutomer validation in model