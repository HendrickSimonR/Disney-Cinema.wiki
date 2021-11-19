# HTML
* `GET / → StaticPagesController#root`

# API Endpoints

### `users`
* `POST /api/users` → 'Api::UsersController#create" - create new user (sign up)
* `GET /api/users/:id` → 'Api::UsersController#show" - return user details (username, profile picture)

### `session`
* `POST /api/session` → `Api::SessionsController#create` - create new session (login)
* `DELETE /api/session` → `Api::SessionsController#destroy` - delete session (logout)

### `movies`
* `GET /api/movies` → `Api::MoviesController#index` - returns movies
* `GET /api/movies/:id` → `Api::MoviesController#show` - returns movie

### `brands`
* `GET /api/brand/:id` → `Api::BrandsController#show` - returns movies in given brand

### `watchlist_movies`
* `GET /api/watchlist_items/:user_id` → `Api::WatchlistItemsController#show` - returns movies saved by the current user 