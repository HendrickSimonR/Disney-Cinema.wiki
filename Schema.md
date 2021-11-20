## `users`

| column name  | data type  |  details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `username`  | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at` | datetime  | not null  |
| `updated_at`  | datetime  |  not null 

* `has_many` `movies` `through` `watchlist_movies`
* index on `username, unique: true`
* index on `session_token, unique: true`

## `movies`

| column name | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `title` | string  | not null, indexed  |
| `description`  | text  | not null  |
| `video_url` | string  | not null  |
| `rating` | string  | not null |
| `runtime`  | string  | not null  |
| `brand_id` | string  | not null  |
| `year`  | integer  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at` | datetime  | not null  |

* `belongs_to` brands
* index on `title`
* `brand_id` references `brands`

## `brands`

| column name | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
|  `name` | string  | not null, indexed  |
| `created_at` | datetime| not null  |
| `updated_at` | datetime  | not null  |

* index on `name`
* `has_many movies`

## `watchlist_movies`

| column name | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `movie_id` | integer  | not null, indexed  |
| `user_id` | integer  | not null, indexed  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  | 

* `belongs_to user`
* `belongs_to movie`
* index on `movie_id`
* index on `[user_id, movie_id], unique: true`
* `user_id` references `users`
* `movie_id` references `movies`


## BONUS

## `comments` 

| column name | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed  |
| `comment` | text | not null |
| `movie_id` | integer  | not null, indexed  |
| `likes` | integer  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

* `belongs_to user`
* index on `movie_id`
* `movie_id` references `movies`


