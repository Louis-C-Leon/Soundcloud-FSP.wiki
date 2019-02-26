## Users

| **column name**     | **data type**  | **details**                               |
|-----------------|------------|-------------------------------------------|
|`id`|integer|not null, primary key|
| `screen_name`        | string     | not null, indexed |
|`email`|string|not null, indexed, unique|
|`full_name`|string|optional|
| `password_digest` | string     | not null          |
| `session_token`   | string     | not null, indexed, unique  |

* index on `email, unique: true`
* index on `screen_name`
* index on `session_token, unique: true`

## Songs
| **column name**     | **data type**  | **details** |
|--------------|------------|---------------------------------------------------|
|`id`|integer|not null, primary key|
| `title`        | string     | not null, indexed        |
| `description`  | string     | optional |
| `label`        | string     | optional     |
| `release_date` | date       | not null, indexed             |
| `artist_id`    | integer     | not null, indexed, foreign key             |

* `artist_id` references `users`
* index on `title`
* index on `release_date` 
* index on `artist_id`

## Comments
|**column name** | **data type** | **details** |
|----------------|---------------|------------|
|`id`|integer|not null, primary key|
|`author_id`| integer| not null, indexed, foreign key|
| `song_id`|integer| not null, indexed, foreign key|
|`body`|text|not null|

* `author_id` references the `users`
* `song_id` references `songs`
* index on `author_id`
* index on `song_id`