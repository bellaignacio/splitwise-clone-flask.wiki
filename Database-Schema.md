## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| first_name      | string(50) | not null                  |
| last_name       | string(50) | not null                  |
| email           | string(50) | not null, indexed, unique |
| phone_number    | string(10) | unique                    |
| hashed_password | string(255)| not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |

## `friendships`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| friend_id   | integer   | not null, foreign key |
| bill        | decimal   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table
* `friend_id` references `users` table

## `bills`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| friendship_id| integer   | not null, foreign key |
| amount_due   | decimal   | not null              |
| is_settled   | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `friendship_id` references `friendship` table

## `expenses`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| description  | string(50)| not null              |
| total_amount | decimal   | not null              |
| creator_id   | integer   | not null, foreign key |
| is_settled   | boolean   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `creator_id` references `users` table

## `expense_participants`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| expense_id    | integer   | not null, foreign key |
| friendship_id | integer   | not null, foreign key |
| amount_due    | decimal   | not null              |
| is_settled    | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `expense_id` references `expenses` table
* `friendship_id` references `friendship` table

## `comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| comment     | string    | not null              |
| expense_id  | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `expense_id` references `expenses` table
* `user_id` references `users` table
