## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `profile_image_url`   | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `books`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null, indexed     |
| `author` | string   | not null, indexed, foreign key |
| `published_date` | string | |
| `cover_img_url`| string | |

## `reviews`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `book_id`    | integer   | not null, indexed, foreign key     |
| `reviewer_id`  | integer   | not null, indexed, foreign key     |
| `rating`     | integer   | not null              |
| `review`     | text      |                       |
| `created_at` | datetime | not null               |
| `updated_at` | datetime  | not null              |

## `user's books`

| column name  | data type | details                |
|--------------|-----------|------------------------|
| `id`         | integer   | not null, primary key  |
| `book_id`    | integer   | not null, indexed, foreign key      |
| `user_id`    | integer   | not null, indexed, foreign key      |
| `review_id`  | integer  | indexed, foreign key      |
| `status`     | string    | not null, only: read, to be read |
| `created_at` | datetime  | not null               |
| `updated_at` | datetime  | not null               |