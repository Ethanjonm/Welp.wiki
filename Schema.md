## `users`

| column name | data type | details |
|---|---|---|
| `id`  | bigint  |  not null, primary key |
|  `username` | string  |  not null, indexed |
| `email`  | string  |  not null, indexed |
| `password_digest`  | string  |  not null |
|  `session_token` | string  |  not null, indexed |
| `created_at`  | datetime  |  not null |
| `updated_at`  | datetime  | not null  |


- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many reviews`



## `reviews`
| column name | data type | details |
|---|---|---|
| `id` | bigint |  not null, primary key |
|  `body` | text  |  not null |
|  `rating` |  integer |  not null |
|  `user_id` | integer  |  not null, indexed, foreign key |
| `business_id`  |  integer |  not null, indexed, foreign key |
|  `created_at` | datetime  |  not null |
| `updated_at`  | datetime  | not null  |


- index on `user_id`
- index on `business_id`
- `belongs_to user`
- `belongs_to business`

## `business`
|  column name | data type  |  details |
|---|---|---|
| `id`  |  bigint | not null  |
|  `name` | string  |  not null |
| `city`  | string  |  not null |
| `state`  | string  | not null |
| `phone_number`  | string  | not null |
|  `price_range` | string  |  not null |
|  `category` | string  |  not null |
| `hours`  | string  |  not null |
| `latitude`  | string  |  not null |
| `longitude`  | string  |  not null |
| `created_at`  |  datetime |  not null |
|  `updated_at` |  datetime | not null  |

- index on `name`

