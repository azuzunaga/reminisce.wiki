## API Endpoints

### users
   * `GET /api/users/:id` - get user
   * `POST /api/users` - sign up
### projects
   * `GET /api/projects/:projectId` - get project
   * `POST /api/projects` - create new project
   * `DELETE /api/projects/:projectId` - remove project
### session (?)
   * `POST /api/session` - log in
   * `DELETE /api/session` - sign out
### commits
   * `POST /branches/:branchId/commits` - create new commit
### branches
   * `GET /branches/:branchId/commits` - get commits associated with branch
   * `POST /branches` - create new branch
   * `
### documents
   * `GET /branches/:branchId/documents/:documentId` - get document
   * `POST /branches/:branchId/documents` - create new document
### revisions
  
## Frontend Routes

   * `/` - splash page
   * `/login`
   * `/signup`
   * `/dashboard` - projects homepage
   * `/projects/projectId` - project show page
   * `/document/documentId` - document show page/edit page
   * `/document/new` - document creation page