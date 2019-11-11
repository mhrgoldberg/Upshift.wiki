## users

| Column Name     | Data Type | Details                   |
|-----------------|---------- |---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| city            | string    |                           |
| state           | string    |                           |
| country         | string    |                           |
| primary_sport   | string    |                           |
| age             | integer   |                           |
| gender          | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

`has_many :workouts`
`has_many :routes`
`has_one  :goals`

* `primary_sport` is an optional dropdown of `running, cycling, multisport, triathlon`
* `gender` is a dropdown of `male, female, other`
*  profile picture will be stored on AWS


___________________________________________________________________________________________________________________________
## goals

| Column Name     | Data Type | Details                   |
|-----------------|---------- |---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, indexed         |
| goal_1          | text      |                           |
| goal_2          | text      |                           |
| goal_3          | text      |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* goals are optional but highly encouraged!
___________________________________________________________________________________________________________________________
## routes

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| distance       | float     | not null, indexed     |
| type           | string    | not null, indexed     |
| elevation_gain | float     | not null              |
| elevation_loss | float     | not null              |
| max_elevation  | float     | not null              |
| avg_speed      | float     | not null              |
| data           | xml       | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to :user`
`has_many :workouts`
`has_one :training_stats`

* `type` is a dropdown of `running, cycling, swimming`
* not all routes are associated with a workout
* new workouts must have associated route


___________________________________________________________________________________________________________________________
## workouts

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| route_id       | integer   | not null, indexed     |
| title          | string    | not null, indexed     |
| type           | string    | not null, indexed     |
| total_duration | bigint    | not null              |
| avg_hr         | integer   |                       |
| resting_hr     | integer   |                       |
| fatigue        | integer   |                       |
| mood           | integer   |                       |
| motivation     | integer   |                       |
| quality        | integer   |                       |
| comment        | text      |                       |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to :user`
`belong_to :route`

* `type` is a dropdown of `running, cycling, swimming`
* physiological and recovery data is stored in workout table
* `fatigue, mood, motivation, quality` are dropdowns ranked on a 1-5 scale
* must have a corresponding route
