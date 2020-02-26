## **`users`**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `name`          | string    | not null                  |
| `email`         | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
|`session_token`  | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

## **`stories`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `title`     | string    | not null, indexed, unique      |
| `body`      | string    | not null                       |
| `image`     | string    |                                |
| `author_id` | integer   | not null, indexed, foreign key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |
* `author_id` references `users`

## **`responses`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `body`      | string    | not null                       |
| `author_id` | integer   | not null, indexed, foreign key |
| `story_id`  | integer   | not null, indexed, foreign key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |
* `author_id` references `users`
* `story_id` references `stories`

## **`follows`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
|`follower_id`| integer   | not null, indexed, foreign key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |
* `user_id` and `follower_id` references `users`

## **`claps`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `story_id`  | integer   | not null, indexed, foreign key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `user_id` references `users`
* `story_id` references `stories`