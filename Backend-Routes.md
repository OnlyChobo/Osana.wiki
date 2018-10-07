## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `teams`
* `GET /api/teams` - returns relevant teams (filtered by data/params)
* `GET /api/teams/:id` - returns team
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - edit a team
* `DELETE /api/teams/:id` - remove a team

### `comments`
* `GET /api/comments` - returns relevant comments (filtered by data/params)
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment

### `projects`
* `GET /api/projects` - returns relevant projects (filtered by data/params)
* `GET /api/projects/:id` - returns project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

### `sections`
* `GET /api/sections` - returns relevant sections (filtered by data/params)
* `POST /api/sections` - creates a section
* `PATCH /api/sections/:id` - edit a section
* `DELETE /api/sections/:id` - remove a section

### `tasks`
* `GET /api/tasks` - returns relevant tasks (filtered by data/params)
* `GET /api/tasks/:id` - returns task
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - remove a task

### `favourites`
* `GET /api/favourites` - returns relevant favourites (filtered by data/params)
* `POST /api/favourites` - creates a favourite
* `DELETE /api/favourites/:id` - remove a favourite

### `likes`
* `GET /api/likes` - returns relevant likes (filtered by data/params)
* `POST /api/likes` - creates a like
* `DELETE /api/likes/:id` - remove a like

### `team_memberships`
* `GET /api/team_memberships` - returns relevant team_memberships (filtered by data/params)
* `POST /api/team_memberships` - creates a team_membership
* `DELETE /api/team_memberships/:id` - remove a team_membership
