
# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| created_at  | datetime  | not null                  |


## `subbreadit`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| name        | string    | not null                |
| description | string    | not null                |
| moderator   | integer   | not null, foreign key   |
| created_at  | datetime  | not null                |

* `moderator` references `users` table


## `subscriptions`

| column name   | data type | details                 |
|---------------|-----------|-------------------------|
|id             | integer   | not null, primary key   |
|user_id        | integer   | not null, foreign key   |
|subbreadit_id   | integer   | not null, foreign key   |
|created_at     | datetime  | not null                |

* `user_id` references `users` table
* `subbreadit_id` references `subbreadit` table


## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| body          | string    | not null              |
| user_id       | integer   | not null, foreign key |
| toast_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  |                       |

* `user_id` references `users` table
* `toast_id` references `toasts` table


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

* `user_id` references `user` table
