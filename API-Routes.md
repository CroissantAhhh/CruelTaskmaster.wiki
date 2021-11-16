# Workspaces

* `GET /workspaces/byUser/:userId` - Gets all workspaces that belong to a user
* `POST /workspaces` - Creates a new workspace
* `PUT /workspaces/:workspaceId` - Edits a workspace
* `DELETE /workspaces/:workspaceId` - Deletes a workspace, and everything associated with it

# TaskLists

* `GET /tasklists/byWorkspace/:workspaceId` - Gets all task lists that belong to a workspace
* `POST /tasklists` - Creates a new task list, under a workspace
* `PUT /tasklists/:tasklistId` - Edits the details of a task list
* `DELETE /tasklists/:tasklistId` - Deletes a task list and, everything associated with it

# Tasks

* `GET /tasks/byTasklist/:tasklistId` - Gets all tasks that belong to a task list
* `POST /task` - Creates a new task, under a task list
* `PUT /tasks/:taskId` - Edits the details of a task
* `DELETE /tasks/:taskId` - Deletes a task, and everything associated with it

# TaskNotes

* `GET /tasknotes/byTask/:taskId` - Gets all task notes that belong to a task
* `POST /tasklists` - Creates a new task note, under a task
* `PUT /tasklists/:tasklistId` - Edits the details of a task note
* `DELETE /tasklists/:tasklistId` - Deletes a task note

