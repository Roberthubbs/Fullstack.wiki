## HTML 
  * `GET``StaticPages#root` 

### HTML Endpoints 
* `Users` 
   * `GET api/users` retrieve all user data 
   * `POST api/users` sign up page 


* `Session` 
  * `POST api/session` - login 
  * `DELETE api/session`-destroy session/ logout
* `Projects`
  * `GET /api/projects` - returns project index if relevant
  * `GET /api/projects/:id` - returns project
  * `POST /api/projects` - creates a project
  * `PATCH /api/projects/:id` - edit a project
  * `DELETE /api/projects/:id` - remove a project

Note: Likes will show up as a component count on the projects GET page


