# Backend Routes

### HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - dashboard
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `teams`

* `GET /api/teams/:user_id` - all teams for a user
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - edit a team
* `DELETE /api/teams/:id` - remove a team

### `projects`

* `GET /api/projects/:team_id` - all projects for a team
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

### `tasks`

* `GET /api/tasks/:user_id/:team_id` - all tasks for a user within their team
* `GET /api/tasks/:id` - returns a task
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - remove a task