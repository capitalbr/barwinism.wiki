Database Schema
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


## `tracks`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed, unique |
| `artist`          | string    | not null, indexed, unique | 
|`upvotes`          | integer   |                           |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `annotations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, unique |
| `track_id`        | integer   | not null, indexed, unique | 
|`upvotes`          | integer   |                           |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `annotations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, unique |
| `track_id`        | integer   | not null, indexed, unique | 
|`upvotes`          | integer   |                           |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |