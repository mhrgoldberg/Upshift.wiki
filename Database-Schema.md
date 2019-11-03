## Users

| Column Name     | Data Type | Details                   |
|-----------------|---------- |---------------------------|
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

`has_many workouts`
`has_many routes`
* primary_sport is a optional dropdown of `running, cycling, multisport, triathlon`
* gender is a dropdown of `male, female, other`
* goals are optional but highly encouraged!
___________________________________________________________________________________________________________________________

## Routes

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| distance       | integer   | not null, indexed     |
| elevation_gain | integer   | not null              |
| elevation_loss | integer   | not null              |
| gpx            | text      | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to user`
`has_one workouts`
* routes store data about workout profile and full gpx file
* routes are not reused for similar workouts, for best accuracy the gpx file should be unique to the specific workout
* the gpx file holds all workout data. See below link for the wiki about the file format:
[gpx wikipedia](https://en.m.wikipedia.org/wiki/GPS_Exchange_Format)


___________________________________________________________________________________________________________________________
## Workouts

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, indexed     |
| route_id       | integer   | not null, indexed     |
| title          | string    | not null, indexed     |
| total_duration | integer   | not null              |
| avg_hr         | integer   |                       |
| resting_hr     | integer   |                       |
| workout_goal   | string    |                       |
| fatigue        | integer   |                       |
| mood           | integer   |                       |
| motivation     | integer   |                       |
| quality        | integer   |                       |
| comment        | text      |                       |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

`belongs_to: user`
`belong_to: route`
*  physiological and recovery data is stored in workout table
* `fatigue, mood, motivation, quality` are dropdowns ranked on a 1-5 scale

