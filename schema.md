# Database Schema
## `users`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique |
| `image_url` | string | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `businesses`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `owner_id` | integer | indexed, foreign key |
| `name` | string | not null, indexed |
| `address` | string | not null, indexed |
| `city` | string | not null, indexed |
| `state` | string | not null, indexed |
| `zipcode` | integer | not null, indexed |
| `phone` | string | |
| `url` | string | |
| `lat` | float | |
| `lon` | float | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
+ `owner_id` references `users`

## `reviews` 
| column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `business_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `rating` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
+ `author_id` references `users`
+ `business_id` references `businesses`
+ index on `[:business_id, :user_id], unique: true`
