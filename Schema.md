## `users`

| column name  | data type  |  details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| username  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  |  not null 

* index on `username, unique: true`
* index on `session_token, unique: true`

## `movies`

| column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
|  title | string  | not null, indexed  |
| description  | text  | not null  |
| runtime  | string  | not null  |
| rating  | string  | not null  |
| likes  | integer  | not null  |
| year  | integer  | not null  |
| created_at  | datetime  | not null  |
| updated_at | datetime  | not null  |

* index on `title`

## `themes`

| column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
|  name | string  | not null, indexed  |
| created_at | datetime| not null  |
| updated_at | datetime  | not null  |

* index on `name`

## `watchlist`

| column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
|  movie_id | integer  | not null, indexed  |
| user_id| integer  | not null, indexed  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  | 

* index on `movie_id`
* index on `user_id`
* `user_id` references `users`
* `movie_id` references `movies`


## `tags` 

| column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
|  movie_id | integer  | not null, indexed  |
| theme_id | integer  | not null, indexed  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on `movie_id`
* index on `theme_id`
* `theme_id` references `theme`
* `movie_id` references `movies`

## `comments` 

| column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
|  comment | text | not null |
| movie_id | integer  | not null, indexed  |
| likes | integer  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* index on `movie_id`
* `movie_id` references `movies`


