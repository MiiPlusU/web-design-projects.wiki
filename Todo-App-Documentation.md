# Todo App Documentation

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [API Documentation](#api-documentation)
3. [Frontend (React) Components](#frontend-react-components)
4. [UI Documentation](#ui-documentation)

---

## Architecture Overview

The **Todo App** is a full-stack application with the following components:

- **Frontend**: A React-based single-page application (SPA) that communicates with the backend API to manage tasks.
- **Backend**: A Django REST framework that provides a RESTful API for creating, reading, updating, and deleting (CRUD) tasks.
- **Database**: Uses an SQLite database by default (can be replaced with PostgreSQL or other databases).

---

## API Documentation

The backend provides the following API endpoints:

### Endpoints

- **GET /api/todos/** - Fetch all tasks
- **POST /api/todos/** - Create a new task
- **GET /api/todos/:id/** - Fetch a single task by ID
- **PUT /api/todos/:id/** - Update a task by ID
- **DELETE /api/todos/:id/** - Delete a task by ID

### Task Model

```json
{
  "id": 1,
  "title": "Buy groceries",
  "description": "Milk, Eggs, Bread",
  "completed": false,
  "created_at": "2024-09-28T10:23:48Z",
  "updated_at": "2024-09-28T10:23:48Z"
}
