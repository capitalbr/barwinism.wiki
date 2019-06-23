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
| `body`            | string    | not null                  | 
| `artist_collaborators_id`| integer   | not null, indexed  |
| `album_id`        | integer   | not null, indexed         | 
| `cover_art`       | string    | nut null                  |     
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `title, unique: true`
+ index on `album_id`
+ index on `artist_collaborators_id`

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

## `artist_collaborators (join table)`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `track_id`        | string    | not null, indexed         |
| `artist_id`       | integer   | not null, indexed         |       
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `track_id`
+ index on `artist_id`

## `artist`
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

## `about`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `track_id`        | integer   | not null, indexed, unique |
| `body`            | string    | not null, unique          |
| `upvotes`         | integer   |                           |    
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `track_id, unique: true`

## `suggestions`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `annotation_id`   | integer   |                           |
| `about_id`        | integer   |                           |
| `body`            | string    | not null                  |
| `upvotes`         | integer   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ presence true of only one of (annotation_id, about_id)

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