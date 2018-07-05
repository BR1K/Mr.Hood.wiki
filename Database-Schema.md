## Users

| Column Name     | Data Type | Detail                |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| first_name      | string    | not null              |
| last_name       | string    | not null              |
| email           | string    | not null, unique      |
| password_digest | string    | not null, unique      |
| session_token   | string    | not null, unique      |
| created_at      | date      | not null              |
| updated_at      | date      | not null              |