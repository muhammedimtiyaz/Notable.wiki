# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ has_many reservations
+ has_many favorites
+ has_many restaurants
+ has_many reviews
  
## `restaurants`
| Column Name     | Data Type     |        Requires      |
| :-------------- |:--------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `owner_id`      | integer       | not null, foreign key|
| `name`          | string        | not null, indexed    |
| `address`       | string        | not null             |
| `star`          | integer       | not null             |
| `city`          | string        | not null             |
| `state`         | string        | not null             |
| `zipcode`       | string        | not null             |
| `phone_number`  | string        | not null             |
| `open_time`     | string        | not null             |
| `close_time`    | string        | not null             |
| `cuisine`       | string        | not null             |
| `description `  | string        | optional             |
| `logo`          | string        | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to owner, (owner_id references user)
+ has_many reservations
+ has_many reviews
+ logo: ensure_logo method to set a default logo
  
## `reservations`
| Column Name     | Data Type     |        Requires      |
| :---------------|:------------- |:---------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key|
| `restaurant_id` | string        | not null, indexed    |
| `time`          | string        | not null             |
| `date`          | string        | not null             |
| `seats`         | integer       | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to user, (user_id references user)
+ belongs_to restaurant, (restaurant_id references restaurant)

## `favorites`
| Column Name     | Data Type     |        Requires      |
| :-------------- |:--------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key|
| `restaurant_id` | integer       | not null, foreign key|
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to user, (user_id references user)
+ belongs_to restaurant, (restaurant_id references restaurant)

## `reviews`
| Column Name      | Data Type     |        Requires      |
| :--------------  |:--------------| :--------------------|
| `id`             | integer       | not null, primary key|
| `user_id`        | integer       | not null, foreign key|
| `restaurant_id`  | integer       | not null             |
| `overall rating` | integer       | not null, include:[1,2,3,4,5] |
| `food rating`    | integer       | not null, include:[1,2,3,4,5] |
| `service rating` | integer       | not null, include:[1,2,3,4,5] |
| `ambience rating`| integer       | not null, include:[1,2,3,4,5] |
| `comment`        | text          | optional             |
| `created_at`     | datetime      | not null             |
| `updated_at`     | datetime      | not null             |

+ belongs_to restaurant, (restaurant_id references restaurant)
+ belongs_to user, (user_id references user)


* model level validations for users.