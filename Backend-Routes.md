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

* `GET /api/users/:user_id/teams` - all teams for a user (nested)
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - edit a team
* `DELETE /api/teams/:id` - remove a team

### `projects`

* `GET /api/teams/:team_id/projects` - all projects for a team (nested)
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

### `tasks`

* `GET /api/users/:user_id/teams/:team_id/tasks` - all tasks for a user within their team (nested)
* `GET /api/tasks/:id` - returns a task
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - remove a task