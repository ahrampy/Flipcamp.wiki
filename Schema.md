## Sites

| column name | data type |        details        | 
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| title       | string    | not null, indexed     |
| lat         | float     | not null, indexed     |
| lng         | float     | not null, indexed     |
| type        | string    | not null, indexed     |
| cost        | integer   | not null, indexed     |
| max_guests  | integer   | not null              |
| created at  | datetime  | not null              |
| updated at  | datetime  | not null              |

## Bookings

| column name |    type  |            details             |
|:-----------:|:--------:|:------------------------------:|
| id          | integer  | not null, primary key          |
| site_id     | integer  | not null, indexed, foreign key |
| user_id     | integer  | not null, indexed, foreign key |
| check_in    | datetime | not null                       |
| check_out   | integer  | not null                       |
| num_guests  | integer  | not null                       |
| created at  | datetime | not null                       |
| updated at  | datetime | not null                       |

## Reviews

| column name |    type  |             details             |
|:-----------:|:--------:|:-------------------------------:|
| id          | integer  | not null, primary key           |
| site_id     | integer  | not null, indexed, foreign key  |
| user_id     | integer  | not null, indexed, foreign key  |
| rating      | integer  | not null                        |
| body        | string   | not null                        |
| created at  | datetime | not null                        |
| updated at  | datetime | not null                        |

## Users

|   column name   |   type   |          details          |
|:---------------:|:--------:|:-------------------------:|
| id              | integer  | not null, primary key     |
| first_name      | string   | not null, indexed         |
| last_name       | string   | not null, indexed         |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| created at      | datetime | not null                  |
| updated at      | datetime | not null                  |