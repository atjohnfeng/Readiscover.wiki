## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `books`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null, indexed     |
| `author_id` | integer   | not null, indexed     |

## `reviews`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `book_id`    | integer   | not null, indexed     |
| `author_id`  | integer   | not null, indexed     |
| `rating`     | integer   | not null              |
| `review`     | text      |                       |
| `created_at` | datetime | not null               |
| `updated_at` | datetime  | not null              |

## `user's books`

+--------------+-----------+------------------------+
| column name  | data type | details                |
+--------------+-----------+------------------------+
| `id`         | integer   | not null, primary key  |
+--------------+-----------+------------------------+
| `book_id`    | integer   | not null, indexed      |
+--------------+-----------+------------------------+
| `user_id`    | integer   | not null, indexed      |
+--------------+-----------+------------------------+
| `status`     | string    | only: read, to be read |
+--------------+-----------+------------------------+
| `created_at` | datetime  | not null               |
+--------------+-----------+------------------------+
| `updated_at` | datetime  | not null               |
+--------------+-----------+------------------------+
