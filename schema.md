# Database Schema

## `users`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `teams`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `workspace_name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

**NB** Do I need a joins table for users which have many teams and teams who have many users?


## `projects`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | Integer | not null, primary key |
| `project_name` | string | not null, indexed, unique |
| `team_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `team_id` references `teams`
* index on `project_name, unique: true`
* index on `team_id`

**NB** Do I need a joins table for users who have many projects and projects which have many users? && What about team_id uniqueness?


## `tasks`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | Integer | not null, primary key |
| `task_name` | string | not null, indexed, unique |
| `project_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `project_id` references `projects`
* `user_id` references `users`
* index on `task_name, unique: true`
* index on `project_id`
* index on `user_id`
