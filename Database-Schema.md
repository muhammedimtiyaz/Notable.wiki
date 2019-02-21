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
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many reservations
+ has_many favourite_restaurants (through favourites)
+ has_many owned_restaurants
+ has_many reviews
  
## `restaurants`
| Column Name     | Data Type     |        Requires      |
| :-------------- |:--------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `owner_id`      | integer       | not null, foreign key, indexed|
| `name`          | string        | not null, indexed    |
| `address`       | string        | not null, indexed    |
| `star`          | integer       | not null,            |
| `city`          | string        | not null, indexed    |
| `state`         | string        | not null             |
| `zipcode`       | string        | not null             |
| `phone_number`  | string        | not null             |
| `open_time`     | datetime      | not null             |
| `close_time`    | datetime      | not null             |
| `cuisine`       | string        | not null             |
| `description `  | string        | optional             |
| `logo`          | string        | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to owner, (owner_id references user)
+ has_many favouriters (through favorites)
+ has_many reservations
+ has_many reviews
+ logo: ensure_logo method to set a default logo
  
## `reservations`
| Column Name     | Data Type     |        Requires      |
| :---------------|:------------- |:---------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key, indexed|
| `restaurant_id` | integer       | not null, foreign key, indexed    |
| `time`          | string        | not null, indexed    |
| `date`          | string        | not null, indexed    |
| `seats`         | integer       | not null             |
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to user, (user_id references user)
+ belongs_to restaurant, (restaurant_id references restaurant)
+ index on [:user_id, :time, :date], unique: true

## `favorites`
| Column Name     | Data Type     |        Requires      |
| :-------------- |:--------------| :--------------------|
| `id`            | integer       | not null, primary key|
| `user_id`       | integer       | not null, foreign key, indexed|
| `restaurant_id` | integer       | not null, foreign key, indexed|
| `created_at`    | datetime      | not null             |
| `updated_at`    | datetime      | not null             |

+ belongs_to user, (user_id references user)
+ belongs_to restaurant, (restaurant_id references restaurant)
+ index on [:restaurant_id, :user_id], unique: true

## `reviews`
| Column Name      | Data Type     |        Requires      |
| :--------------  |:--------------| :--------------------|
| `id`             | integer       | not null, primary key|
| `user_id`        | integer       | not null, foreign key, indexed|
| `restaurant_id`  | integer       | not null, foreign key, indexed             |
| `overall rating` | integer       | not null, include:[1,2,3,4,5] |
| `food rating`    | integer       | not null, include:[1,2,3,4,5] |
| `service rating` | integer       | not null, include:[1,2,3,4,5] |
| `ambience rating`| integer       | not null, include:[1,2,3,4,5] |
| `comment`        | text          | optional             |
| `created_at`     | datetime      | not null             |
| `updated_at`     | datetime      | not null             |

+ belongs_to restaurant, (restaurant_id references restaurant)
+ belongs_to user, (user_id references user)
+ index on [:restaurant_id, :user_id], unique: true


* model level validations for users.