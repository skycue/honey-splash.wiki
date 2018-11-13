# Backend Routes

***
## HTML
* GET / StaticPagesController#root

## API Endpoints

### users
* GET /api/users - returns users
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### task
* GET /api/users/:user_id/tasks - returns all tasks of the user
* GET /api/lists/:list_id/tasks - returns all tasks of the relevant list
* GET /api/lists/:list_id/tasks/:id - returns a task
* POST /api/lists/:list_id/tasks - creates a task
* PATCH /api/lists/:list_id/tasks/:id - edit a task
* DELETE /api/lists/:list_id/tasks/:id - remove a task

### lists
* GET /api/users/:user_id/lists - returns all lists
* GET /api/users/:user_id/lists/:id - returns a list
* POST /api/users/:user_id/lists/:id - creates a list
* PATCH /api/users/:user_id/lists/:id/edit - edit a list
* DELETE /api/users/:user_id/lists/:id - remove a list

