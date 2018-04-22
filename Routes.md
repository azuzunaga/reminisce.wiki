## API Endpoints

### users
   * `GET /api/users/:id` - get user
   * `POST /api/users` - sign up
### projects
   * `GET /api/projects` - get projects of current user
   * `GET /api/projects/:projectId` - get specific project
   * `POST /api/projects` - create new project
   * `DELETE /api/projects/:projectId` - remove project
### session (?)
   * `POST /api/session` - log in
   * `DELETE /api/session` - sign out
### commits
   * `POST /api/branches/:branchId/commits` - create new commit
   * `GET /api/commits/:commitId` - show page for individual commits
### branches
   * `GET /api/branches/:branchId/commits` - get commits associated with branch
   * `POST /api/branches` - create new branch
### documents
   * `GET /api/branches/:branchId/documents/:documentId` - get document
   * `POST /api/branches/:branchId/documents` - create new document
   * `PUT /api/branches/:branchId/documents/:documentId` - edit document
   * `DELETE /api/branches/:branchId/documents/:documentId` - delete document

## Frontend Routes

   * `/` - splash page
   * `/login`
   * `/signup`
   * `/dashboard` - projects homepage
   * `/projects/projectId/branchId` - project show page
   * `/document/documentId` - document show page/edit page
   * `/document/new` - document creation page
