## Overview
The User Management API allows for CRUD operations on user data, including creating, updating, deleting, and retrieving user information. The API endpoints are accessible under `/api/users` and are integrated with validation and pagination features.

## Endpoints

### POST /api/users/
Create a new user.

- **Request Body**:
    - `username` (string, required): Minimum 4 characters.
    - `email` (string, required): Must be a valid email.
    - `password` (string, required): Minimum 6 characters.
- **Response**: Returns the created user or a 409 error if the username or email is already used.

### GET /api/users/
Retrieve a paginated list of users.

- **Query Parameters**:
    - `page` (integer, optional): Page number (default: 1).
    - `pageSize` (integer, optional): Results per page (1-100, default: 10).
- **Response**: Paginated list of users, including total records and pages.

### GET /api/users/:id
Retrieve a specific user by ID.

- **Path Parameters**:
    - `id` (integer, required): User ID.
- **Response**: User details or 404 if not found.

### PUT /api/users/:id
Update a user by ID.

- **Path Parameters**:
    - `id` (integer, required): User ID.
- **Request Body**: Same fields as in the creation request.
- **Response**: Updated user data or 409 if username/email is used by another user.

### DELETE /api/users/:id
Delete a user by ID.

- **Path Parameters**:
    - `id` (integer, required): User ID.
- **Response**: Deleted user data or 404 if not found.

## Validators
The API uses `express-validator` for input validation. Refer to the validation configurations in `userRouter` for detailed requirements.
