## HTML
   * `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
   * `POST /api/users/` - sign up

### `session`
   * `POST /api/session` - log in 
   * `DELETE /api/session` - log out

### teams
   * `GET /api/users/:user_id/teams` - returns teams that user is in
   * `POST 