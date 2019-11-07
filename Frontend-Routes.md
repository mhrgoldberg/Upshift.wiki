### Components are ordered as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

### The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
____________________________________________________________________________________________________________________________

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
____________________________________________________________________________________________________________________________

* `/feed`
  * `WorkoutFeed`
* `/users/:userId`
  * `UserProfile`
____________________________________________________________________________________________________________________________

* `/users/:userId/workouts`
  * `WorkoutsIndex`
* `/users/:userId/workout/new`
  * `LogWorkoutForm`
* `/users/:userId/workout/:workoutId`
  * `WorkoutShow`

____________________________________________________________________________________________________________________________

* `/routes`
  * `RoutesIndex`
* `/routes/new`
  * `CreateRouteForm`
* `/route/:routeId`
  * `RoutesShow`




