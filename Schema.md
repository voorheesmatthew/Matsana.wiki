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

* index on `workspace_name`

## `users_teams`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `team_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `team_id` references `teams`
* index on `[:user_id, :team_id], unique: true`

## `projects`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | Integer | not null, primary key |
| `project_name` | string | not null, indexed, unique |
| `layout` | string | not null |
| `team_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `team_id` references `teams`
* index on `project_name`
* index on `team_id`

## `users_projects`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `project_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `project_id` references `projects`
* index on `[:user_id, :project_id], unique: true`


## `tasks`

| column name  | data type | details |
| ------------ | --------- | ------- |
| `id` | Integer | not null, primary key |
| `task_name` | string | not null, indexed, unique |
| `description` | text | not null |
| `due_date` | date | not null |
| `project_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `project_id` references `projects`
* `user_id` references `users`
* index on `task_name`
* index on `project_id`
* index on `user_id`
