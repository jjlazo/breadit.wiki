
# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique          |
| hashed_password | varchar   | not null                  |


## `subbreadit`

| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
| name         | string    | not null                |
| description  | string    | not null                |
| moderator_id | integer   | not null, foreign key   |
| created_at   | datetime  | not null                |

* `moderator_id` references `users.id` on `users` table


## `subscriptions`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
|user_id         | integer   | not null, foreign key   |
|subbreadit_id   | integer   | not null, foreign key   |

* `user_id` references `users.id` on `users` table
* `subbreadit_id` references `subbreadits.id` on `subbreadits` table


## `toasts`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null                       |
| body          | string    | not null                       |
| image_url     | string    |                                |
| user_id       | integer   | not null, foreign key          |
| subbreadit_id | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  |                                |

* `user_id` references `users.id` on `users` table
* `subbreadit_id` references `subbreadits.id` on `subbreadits` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| body          | string    | not null              |
| user_id       | integer   | not null, foreign key |
| toast_id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  |                       |

* `user_id` references `users.id` on `users` table
* `toast_id` references `toasts.id` on `toasts` table

