# Session Endpoints

## /me

- GET: Returns current user's information
- PUT: Update current user's information 
- DELETE: Delete current user

## /login

- POST: Logs in user with valid credentials and returns current user's information

## /signup

- POST: Create a new user id and password

# Notes Endpoints

## /me/notebooks

- GET: Return all of current user's notebooks
- POST: Create a new notebook in current user's account
- DELETE: Delete a certain notebook in current user's account

## /me/notebooks/:notebookId

- GET: Returns user's notebook by notebook ID
- PUT: Update user's notebook by notebook ID
- DELETE: Delete a user's notebook by notebook ID

