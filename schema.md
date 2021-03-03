# Database Schema

## `users`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id `   | integer| not null, primary key |
| `name`     | string     |  not null, indexed |
| `email` | string     |    not null, indexed, unique|
| `password_digest` | string   |    not null|
| `session_token` | string     |    not null, indexed, unique|
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on name
* index on email, unique: true
* index on session_token, unique: true

## `events`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `user_id`   | integer      |   not null, foreign key, indexed |
| `city_id`| integer     |    not null, foreign key, indexed |
| `category_id`| integer     |    not null, foreign key, indexed |
| `date_time` | datetime      |    not null |
| `address`  | string     |   not null |
| `country`  | string     |   not null|
| `description`| text      |    not null |
| `num_of_members`| integer      |    not null |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on user_id
* index on city_id
* index on category_id
* user_id references users
* city_id references cities
* category_id references categories

## `categories`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `name`  | string      |   not null|

## `cities`
| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key, indexed |
| `name`  | string     |   not null|

## `stocks_watchlist`

| **column name**       | **data type**          | **details** |
| ------------- |:-------------:| -----:|
| `id `   | integer | not null, primary key, indexed |
| `user_id`   | integer      |   not null, foreign key, indexed |
| `event_id` | integer      |    not null, foreign key, indexed |
| `created_at`| datetime   |    not null|
| `updated_at` | datetime     |    not null|
* index on user_id
* index on event_id
* user_id references users
* event_id references events