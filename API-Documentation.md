# Session Endpoints

## /me

- GET: Return current user's information
- PUT: Update current user's information 
- DELETE: Delete current user

## /login

- POST: Logs in user with valid credentials and returns current user's information

## /signup

- POST: Create a new user id and password

# Notebook Endpoints

## /me/notebooks

- GET: Return all of current user's notebooks
- POST: Create a new notebook in current user's account

## /me/notebooks/:notebookId

- GET: Return user's notebook by notebook ID
- PUT: Update user's notebook by notebook ID
- DELETE: Delete a user's notebook by notebook ID

# Note Endpoints

## /me/notebooks/:notebookId/notes
- GET: Return all of current user's notes in current notebook
- POST: Create a new note in current user's account in current notebook

## /me/notebooks/:notebookId/notes/:notesId
- GET: Return user's note by note ID and notebook ID
- PUT: Update user's note by note ID and notebook ID
- DELETE: Delete a user's note by note ID and notebook ID

# Task Endpoints

## /me/notebooks/:notebookId/tasks
- GET: Return all of current user's tasks in current notebook
- POST: Create a new task in current user's account in current notebook

## /me/notebooks/:notebookdId/tasks/:tasksId
- GET: Return user's task by task ID and notebook ID
- PUT: Update user's task by task ID and notebook ID
- DELETE: Delete a user's task by task ID and notebook ID

# Tags Endpoints

## /me/tags

- GET: Return all of current user's tags
- POST: Create a new tag in current user's account

## /me/tags/:tagsId

- GET: Return user's tag by tag ID
- PUT: Update user's tag by tag ID
- DELETE: Delete a user's tag by tag ID
