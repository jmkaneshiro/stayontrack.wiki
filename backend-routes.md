# Backend Routes
## HTML
+ `GET /StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects/:id` - returns project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edits a project
+ `DELETE /api/projects/:id` - deletes a project and all it's stories

### `stories`
+ `GET /api/projects/:project_id/stories/:id` - returns story
+ `POST /api/projects/:project_id/stories` - creates a story
+ `PATCH /api/projects/:project_id/stories/:id` - edits a story
+ `DELETE /api/projects/:project_id/stories/:id` - removes a story




