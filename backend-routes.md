# HTML
- GET / StaticPagesController#root

# API Endpoints
## users
- GET /users/new - user signup page
- POST /users - create a new user
## session
- GET /session/new - login
- POST /session - logged in
- DELETE /session - logout
## movies
- GET /api/movies - shows entire catalogue of movies
- GET /api/movies/:id - single movie showpage (auto-play movie on render)
## my_lists
- GET /api/my_lists - display all of a user's collection of movies
- POST /api/my_lists - add a movie to a user's collection
- DELETE /api/my_lists/:id - remove a movie from a user's collection
## genres
- GET /api/genres/:id - shows all movies of a particular genre