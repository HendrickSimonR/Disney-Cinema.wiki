# HTML
* `GET / → StaticPagesController#root`

# API Endpoints

### `users`
* `POST /api/users` → `Api::UsersController#create` - create new user (sign up)
* `GET /api/users/:id` → `Api::UsersController#show` - return user details (username, profile picture)

### `session`
* `POST /api/session` → `Api::SessionsController#create` - create new session (login)
* `DELETE /api/session` → `Api::SessionsController#destroy` - delete session (logout)

### `movies`
* `GET /api/movies` → `Api::MoviesController#index` - returns movies
* `GET /api/movies/:id` → `Api::MoviesController#show` - returns movie

### `brands`
* `GET /api/brand/:id` → `Api::BrandsController#show` - returns movies in given brand

### `watchlist_movies`
* `GET /api/users/:user_id/watchlist_movies` → `Api::WatchlistMoviesController#show` - returns movies saved by the current user 
* `POST /api/users/:user_id/watchlist_movies` → `Api::WatchlistMoviesController#create` - adds a movie to the current user's watchlist 
* `DELETE /api/users/:user_id/watchlist_movies` → `Api::WatchlistMoviesController#destroy` - removes movie from current user's watchlist 