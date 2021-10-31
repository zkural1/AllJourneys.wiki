## Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `bio`             | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`


## `trails`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed              |
| `summary`        | text      | not null                       |
| `description`    | text      |                                |
| `length`         | float     | not null                       |
| `elevation_gain` | integer   | not null                       |
| `difficulty`     | string    | not null                       |
| `route_type`     | string    | not null                       |
| `lng`            | float     | not null                       |
| `lat`            | float     | not null                       |
| `time`           | string    | not null,                      |
| `park_id`        | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* `park_id` references `parks`
* index on `name`
* index on `park_id`


## `parks`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | text      | not null              |
| `contact`     | string    | not null              |
| `park_type`   | string    | not null              |
| `lng`         | float     | not null              |
| `lat`         | float     | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `name`

## `reviews`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `rating`      | integer   | not null              |
| `date`        | date      | not null              |
| `review_text` | text      | not null              |
| `user_id`     | integer   | not null, indexed     |
| `trail_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `user_id`
* `user_id` references `users` table
* index on `trail_id`
* `trail_id` reference `trails` table

## `photos`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `caption`    | string    |                                |
| `date`       | date      | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `trail_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `user_id`
* `user_id` references `users` table
* index on `trail_id`
* `trail_id` reference `trails` table
