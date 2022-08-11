## HTML
   * `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
   * `POST /api/users/` - sign up

### `session`
   * `POST /api/session` - log in 
   * `DELETE /api/session` - log out

### `teams`
   * `GET /api/users/:user_id/teams` - returns teams that user is in
   * `POST /api/teams` - creates a team
   * `PATCH /api/teams/:id` - edits team
   * `DELETE /api/teams/:id` - deletes team

### `projects`
   * `GET /api/teams/:team_id/projects` - returns projects that are in a team
   * `POST /api/projects` - creates a project
   * `PATCH /api/projects/:id` - edits a project
   * `DELETE /api/projects/:id` - deletes a project

### `tasks`
   * `GET /api/users/:user_id/tasks` - returns all of a user's tasks 
   * `GET /api/projects/:project_id/tasks` - returns all of a project's tasks
   * `GET /api/sections/:section_id/tasks` - returns all of a section's tasks

### `comments`
   * `GET /api/tasks/:task_id/comments` - returns all of a task's comments

### `likes`
   * `GET /api/comments/:comment_id/likes` - returns all of a comment's likes