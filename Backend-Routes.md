# HTML

* `GET /StaticPagesController#root`

# API Endpoints

## users

* `GET /api/users/:id` - user homepage with weekly and monthly workout totals
* `POST /api/users/` - creates a new user profile

## session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## routes

* `GET /api/routes/:id`- view a route
* `POST /api/routes/`- create a route

## Workouts
* `GET /api/workouts/:id` - veiw a workout
* `POST /api/user/:userId/workouts/` - Create a workout
* `PATCH /api/user/:userId/workouts/:id` - Update a workout
* `DELETE /api/workouts/:id` - Delete a workout

