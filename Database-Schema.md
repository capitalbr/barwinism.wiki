Database Schema
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `avatar`          | string    |                           |
| `cover_art`       | string    |                           |
| `bio`             | string    |                           |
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
| `body`            | string    | not null                  | 
| `album_id`        | integer   | not null, indexed         | 
| `cover_art`       | string    | nut null                  |     
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `title, unique: true`
+ index on `album_id`
+ index on `artist_collaborators_id`
+ foreign_key `album_id` references the `albums` table

## `genre (or tags)`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `genre or tagType`| string    | not null, indexed         |
| `track_id`        | integer   | indexed                   |  
| `artist_id`       | integer   | indexed                   |
| `album_id`        | integer   | indexed                   |     
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `genre (ortagType)`
+ index on `track_id`
+ index on `artist_id`
+ index on `album_id`
+ presence true of only one of (artist_id, track_id, or album_id)
+ foreign_key `track_id` references the `tracks` table
+ foreign_key `artist_id` references the `artists` table
+ foreign_key `album_id` references the `albums` table


## `album`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed, unique |     
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `title, unique: true`
+ index on `track_id`
+ index on `artist_id`

## `album_collaborators (join table)`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `album_id`        | string    | not null, indexed         |
| `artist_id`       | integer   | not null, indexed         |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `album_id`
+ index on `artist_id`
+ foreign_key `album_id` references the `albums` table
+ foreign_key `artist_id` references the `artists` table

## `track_collaborators (join table)`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `track_id`        | string    | not null, indexed         |
| `artist_id`       | integer   | not null, indexed         |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `track_id`
+ index on `artist_id`
+ foreign_key `track_id` references the `tracks` table
+ foreign_key `artist_id` references the `artists` table

## `artists`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `about`           | string    | not null                  |    
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `name, unique: true`



## `annotations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, unique |
| `track_id`        | integer   | not null, indexed, unique |
| `body`            | string    | not null, unique          |
| `highlighted text`| string    | not null, indexed         |
| `upvotes`         | integer   |                           | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `track_id, unique: true`
+ index on `user_id, unique: true`
+ index on `highlighted text`
+ foreign_key `user_id` references the `users` table
+ foreign_key `track_id` references the `tracks` table

## `abouts`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, unique |
| `track_id`        | integer   | not null, indexed, unique |
| `body`            | string    | not null, unique          |
| `upvotes`         | integer   |                           |    
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `track_id, unique: true`
+ index on `user_id, unique: true`
+ foreign_key `user_id` references the `users` table
+ foreign_key `track_id` references the `tracks` table

## `suggestions`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `annotation_id`   | integer   |                           |
| `about_id`        | integer   |                           |
| `user_id`         | integer   | not null, indexed, unique |
| `body`            | string    | not null                  |
| `upvotes`         | integer   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ presence true of only one of (annotation_id, about_id)
+ index on `user_id, unique: true`
+ foreign_key `user_id` references the `users` table
+ foreign_key `annotation_id` references the `annotations` table
+ foreign_key `about_id` references the `abouts` table

## `proposed_edits`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `annotation_id`   | integer   | indexed                   |
| `about_id`        | integer   | indexed                   |
| `body`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `user_id`
+ index on `annotation_id`
+ index on `about_id`
+ presence true of only one of (annotation_id, about_id)
+ foreign_key `user_id` references the `users` table
+ foreign_key `annotation_id` references the `annotations` table
+ foreign_key `about_id` references the `abouts` table


## `comments`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed         |
| `track_id`        | integer   | not null, indexed         |
| `body`            | string    | not null                  |
| `upvotes`         | integer   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `user_id`
+ index on `track_id`
+ foreign_key `user_id` references the `users` table
+ foreign_key `track_id` references the `trackss` table


## `follows` (self join table)
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`     | integer   | not null, indexed         |
| `following_id`    | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `follower_id`
+ index on `following_id`
+ foreign_key `follower_id` references the `users` and `artists` tables
+ foreign_key `following_id` references the `users` and `artists` tables
