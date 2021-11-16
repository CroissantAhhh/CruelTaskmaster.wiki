# Environments

* `GET /environments/byUser/:userId` - Gets all environments that belong to a user
* `POST /environments` - Creates a new environment
* `PUT /environments/:environmentId` - Edits an environment
* `DELETE /environment/:environmentId` - Deletes an environment, and everything associated with it

# Jobs

* `GET /jobs/byEnvironment/:environmentId` - Gets all jobs that belong to an environment
* `POST /jobs` - Creates a new job, under an environment
* `PUT /jobs/:jobId` - Edits the details of a job
* `DELETE /jobs/:jobId` - Deletes a job and, everything associated with it

# Tasks

* `GET /tasks/byJob/:jobId` - Gets all tasks that belong to a job
* `POST /task` - Creates a new task, under a job
* `PUT /tasks/:taskId` - Edits the details of a task
* `DELETE /tasks/:taskId` - Deletes a task

