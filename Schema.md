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
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `title`           | string    | not null                        |
| `description`     | text      |                                 |
| `type`            | string    | not null                        |         
| `author_id`       | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ `author_id` references `users`
+ index on [:id, :author_id]`
+ index on `title` # possibly to allow searching later on

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `followed_id`     | integer   | not null, indexed, foreign key |
| `follower_id`     | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `followed_id` references `users`
+ `follower_id` references `users`
+ index on [:followed_id, :follower_id]

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `post_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `post_id` references `posts`
+ `user_id` references `users`
+ index on [:post_id, :user_id]

## `reblogs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `author_id`       | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |
| `body`            | text      |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `author_id` references `users`
+ `post_id` references `posts`
+ index on [:user_id, :author_id, :post_id]
