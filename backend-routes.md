# HTML
- GET / StaticPagesController#root

# API Endpoints
## users
- POST /api/users - user signup
- GET /api/users/:id (user's homepage, showing movies by categories (e.g. saved movies, movies by genre, etc.))
## movies
- GET /api/movies - shows entire catalogue of movies
- GET /api/movies/:id - single movie showpage (auto-play movie on render)
## saved_movies
- GET /api/saved_movies - shows all of a user's saved movies
## genres
- GET /api/genres/:id - shows all movies of a particular genre