![SplitSmart Database Schema](https://github.com/bellaignacio/splitwise-clone-flask/assets/82012357/32e99ee8-964e-46b4-9096-64b95a02bd0d)

[Database Schema Diagram](https://dbdiagram.io/d/SplitSmart-Database-Schema-648eae6702bd1c4a5ea89a62)

## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| first_name      | string     | not null                  |
| last_name       | string     | not null                  |
| email           | string     | not null, unique          |
| phone_number    | string     | unique                    |
| image_url       | string     | not null                  |
| hashed_password | string     | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |

## `friendships`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| friend_id   | integer   | not null, foreign key |
| bill        | decimal   | not null              |
| is_active   | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table
* `friend_id` references `users` table

## `expenses`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| description  | string    | not null              |
| amount       | decimal   | not null              |
| creator_id   | integer   | not null, foreign key |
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
* `friendship_id` references `friendships` table

## `payments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| friendship_id | integer   | not null, foreign key |
| amount        | decimal   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `friendship_id` references `friendships` table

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
