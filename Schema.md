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
- `has_many reviews_businesses through reviews source:business`


## `reviews`
| column name | data type | details |
|---|---|---|
| `id` | bigint |  not null, primary key |
|  `body` | text  |  not null |
|  `rating` |  integer |  not null |
|  `user_id` | integer  |  not null |
| `business_id`  |  integer |  not null |
|  `created_at` | datetime  |  not null |
| `updated_at`  | datetime  | not null  |

## `business`
|  column name | data type  |  details |
|---|---|---|
| `id`  |  bigint | not null  |
|  `name` | string  |  not null |
| `location`  | string  |  not null |
|  `category` | string  |  not null |
| `hours`  | string  |  not null |
| `created_at`  |  datetime |  not null |
|  `updated_at` |  datetime | not null  |
