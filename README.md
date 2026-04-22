# Autonomous Task Tracker
A straightforward Node.js application for managing tasks with an in-memory store. This project exposes a RESTful API to perform CRUD operations on tasks.

## Setup
1.  Ensure you have Node.js installed.
2.  Clone this repository.
3.  Navigate to the project directory.
4.  Run `node index.js` to start the server.

The server will be accessible at `http://localhost:3000`.

## API Endpoints

### `GET /tasks`
Retrieves a list of all tasks.

### `POST /tasks`
Creates a new task.
-   **Request Body:** `{"title": "Task title"}`
-   **Response:** `201 Created` with the new task object.

### `PATCH /tasks/:id`
Updates an existing task by its ID.
-   **Request Body:** `{"title": "New title", "done": true}` (fields are optional)
-   **Response:** `200 OK` with the updated task object.

### `DELETE /tasks/:id`
Deletes a task by its ID.
-   **Response:** `204 No Content` on successful deletion.