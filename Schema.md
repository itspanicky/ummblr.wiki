## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `posts`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    |                           |
| `description`     | text      |                           |
| `type`            | string    | not null                  |         
| `author_id`       | integer   | not null, indexed, foreign key  |
| `reblog_id`       | integer   |                           |     # bonus feature
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `author_id` references `users`
+ index on [:id, :author_id]`

## `follows`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `followed_id`     | integer   | not null, indexed, foreign key |
| `follower_id`     | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `followed_id` references `users`
+ `follower_id` references `users`
+ index on [:followed_id, :follower_id]

## `likes`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `post_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `post_id` references `posts`
+ `user_id` references `users`
+ index on [:post_id, :user_id]