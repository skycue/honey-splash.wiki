# Frontend Routes

***
Components organized as:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

These routes will render components in between NavBar and Footer:
* /login
  * SessionForm
* /signup
  * SessionForm

* /tasks/new
  * TaskForm
* /tasks/:taskId
  * TaskShow
* /tasks/:taskId/edit
  * TaskForm

* /lists/new
  * ListForm
* /lists/:listId
  * ListShow
* /lists/:listId/edit
  * ListForm