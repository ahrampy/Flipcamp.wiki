## `users`

|    column name    |   type   |          details          |
|:-----------------:|:--------:|:-------------------------:|
| `id`              | integer  | not null, primary key     |
| `first_name`      | string   | not null                  |
| `last_name`       | string   | not null                  |
| `email`           | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created at`      | datetime | not null                  |
| `updated at`      | datetime | not null                  |

## `sites`

|  column name  | data type |        details        | 
|:-------------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, foreign key |
| `title`       | string    | not null              |
| `title`       | string    | not null              |
| `description` | string    | not null              |
| `lat`         | float     | not null              |
| `lng`         | float     | not null              |
| `site_type`   | string    | not null              |
| `cost`        | integer   | not null              |
| `max_guests`  | integer   | not null              |
| `created at`  | datetime  | not null              |
| `updated at`  | datetime  | not null              |

* `user_id` belongs to a `user`

## `bookings`

|  column name  |    type  |            details             |
|:-------------:|:--------:|:------------------------------:|
| `id`          | integer  | not null, primary key          |
| `site_id`     | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `check_in`    | datetime | not null                       |
| `check_out`   | datetime | not null                       |
| `num_guests`  | integer  | not null                       |
| `created at`  | datetime | not null                       |
| `updated at`  | datetime | not null                       |

* `user_id` belongs to the `user` that has a `booking` at the `site`
* `site_id` belongs to the `site` that has a `booking`

## `reviews`

|  column name  |    type  |             details             |
|:-------------:|:--------:|:-------------------------------:|
| `id`          | integer  | not null, primary key           |
| `site_id`     | integer  | not null, indexed, foreign key  |
| `user_id`     | integer  | not null, indexed, foreign key  |
| `rating`      | integer  | not null                        |
| `body`        | string   | not null                        |
| `recommend`   | string   | not null                        |
| `created at`  | datetime | not null                        |
| `updated at`  | datetime | not null                        |

* `user_id` belongs to the `user` that wrote the `review`
* `site_id` belongs to the `site` that received a `review`