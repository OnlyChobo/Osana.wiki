Welcome to the Osana wiki!

# Schema #

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`task_id  `       | integer   | not null, indexed
`body`            | string    | not null
`user_id`         | integer   | not null, indexed


## `favourites`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id `        | integer   | not null, indexed
`project_id  `    | integer   | not null, indexed


## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `       | integer   | not null, indexed
`comment_id`      | integer   | not null, indexed


## `passwords`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `       | string    | not null, indexed
`bcrypt_password` | string    | not null


## `projects`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null
`description`     | string    |
`team_id`         | integer   | not null, indexed


## `sections`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null
`project_id  `    | string    | not null, indexed
`order`           | string    | not null, unique


## `sessions`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`session_token  ` | string    | not null, indexed, unique
`user_id`         | integer   | not null, indexed
`expires_at`      | datetime  | not null
`expired`         | boolean   |


## `tasks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null
`order`           | integer   | not null, unique
`description`     | text      |
`user_assigned`   | integer   | not null, indexed
`user_completed`  | integer   | not null, indexed
`due_date`        | date      |
`completed`       | boolean   |
`section_id`      | integer   | not null, indexed


## `team_memberships`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`team_id  `       | integer   | not null, indexed
`user_id`         | integer   | not null, indexed


## `teams`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name`            | string    | not null


## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`role`            | string    |
`department`      | string    |
`pronoun`         | string    |
`about_me`        | text      |
`vacation_ind`    | boolean   |
