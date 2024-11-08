## Overview
The Post Management API supports CRUD operations for posts and features functionalities to manage categories and comments associated with each post. Endpoints are available under `/api/posts`.

## Endpoints

### POST /api/posts/
Create a new post.

- **Request Body**:
    - `title` (string, required): The title of the post.
    - `content` (string, required): The content of the post.
    - `userId` (integer, required): ID of the user authoring the post.
- **Response**: Returns the created post or a 404 if `userId` is invalid.

### GET /api/posts/
Retrieve a paginated list of posts with authors, categories, and comments.

- **Query Parameters**:
    - `page` (integer, optional): Page number (default: 1).
    - `pageSize` (integer, optional): Results per page (1-100, default: 10).
- **Response**: Paginated list of posts.

### GET /api/posts/:id
Retrieve a specific post by ID with associated categories and comments.

- **Path Parameters**:
    - `id` (integer, required): Post ID.
- **Response**: Post details or 404 if not found.

### PUT /api/posts/:id
Update a post by ID.

- **Path Parameters**:
    - `id` (integer, required): Post ID.
- **Request Body**:
    - `title` (string, required): Updated title.
    - `content` (string, required): Updated content.
- **Response**: Updated post data or 404 if not found.

### DELETE /api/posts/:id
Delete a post by ID.

- **Path Parameters**:
    - `id` (integer, required): Post ID.
- **Response**: Deleted post data or 404 if not found.

## Additional Functionalities

### POST /api/posts/:id/categories
Add a category to a post.

- **Request Body**:
    - `name` (string, required): Name of the category.
- **Response**: Adds the category to the post.

### GET /api/posts/:id/categories
Retrieve all categories for a post.

- **Response**: List of categories associated with the post.

### POST /api/posts/:id/comments
Add a comment to a post.

- **Request Body**:
    - `content` (string, required): The comment content.
    - `userId` (integer, required): ID of the commenting user.
- **Response**: Adds the comment or returns 404 if `userId` is invalid.

### GET /api/posts/:id/comments
Retrieve comments for a post.

- **Response**: List of comments associated with the post.

## Validators
The API uses `express-validator` for input validation, ensuring that all fields meet the required format before processing.
