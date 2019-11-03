## users

| Column Name     | Data Type | Details                   |
|-----------------|---------- |---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| location        | text      | not null, indexed         |
| primary_sport   | string    |                           |
| age             | integer   | not null                  |
| gender          | string    | not null                  |
| goal_1          | string    |                           |
| goal_2          | string    |                           |
| goal_3          | string    |                           |
| profile_picture | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

`has_many :workouts`
`has_many :routes`
`has_one :training_stats`
* primary_sport is a optional dropdown of `running, cycling, multisport, triathlon`
* gender is a dropdown of `male, female, other`
* goals are optional but highly encouraged!
___________________________________________________________________________________________________________________________

## routes

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| distance       | float     | not null, indexed     |
| elevation_gain | float     | not null              |
| elevation_loss | float     | not null              |
| max_elevation  | float     | not null              |
| gpx            | text      | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to :user`
`has_many :workouts`
'has_one :training_stats'
* routes store data about workout profile and full gpx file
* not all routes are associated with a workout workouts
* the gpx file holds all workout data, new workouts must have associated route
* More information on gpx files: [gpx wikipedia](https://en.m.wikipedia.org/wiki/GPS_Exchange_Format)


___________________________________________________________________________________________________________________________
## workouts

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| route_id       | integer   | not null, indexed     |
| title          | string    | not null, indexed     |
| total_duration | float     | not null              |
| avg_hr         | integer   |                       |
| resting_hr     | integer   |                       |
| workout_goal   | string    |                       |
| fatigue        | integer   |                       |
| mood           | integer   |                       |
| motivation     | integer   |                       |
| quality        | integer   |                       |
| description    | text      |                       |
| comment        | text      |                       |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to :user`
`belong_to :route`
* physiological and recovery data is stored in workout table
* `fatigue, mood, motivation, quality` are dropdowns ranked on a 1-5 scale
* must have a corresponding route

___________________________________________________________________________________________________________________________
## training_stats

| Column Name         | Data Type | Details               |
|---------------------|-----------|-----------------------|
| id                  | integer   | not null, primary key |
| user_id             | integer   | not null, indexed     |
| total_run_distance  | float     | not null              |
| total_run_duration  | float     | not null              |
| total_bike_distance | float     | not null              |
| total_bike_duration | float     | not null              |
| total_distance      | float     | not null              |
| total_duration      | float     | not null              |
| avg_fatigue         | float     | not null              |
| avg_mood            | float     | not null              |
| avg_motivation      | float     | not null              |
| avg_quality         | float     | not null              |
| created_at          | datetime  | not null              |
| updated_at          | datetime  | not null              |

`belongs_to :user`

* Totals will have a display page
* Some totals will also be displayed on workout feed