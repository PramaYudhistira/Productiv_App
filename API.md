# 🔌 API Documentation

Complete API reference for the Todo List application backend.

## Base URL

```
http://localhost:5000
```

## Authentication

The API uses JWT (JSON Web Tokens) for authentication. Include the token in the Authorization header:

```http
Authorization: Bearer <your-jwt-token>
```

## Response Format

All API responses follow this structure:

```json
{
  "data": "response data here",
  "message": "success/error message", 
  "status": "success/error"
}
```

## Endpoints

### Authentication

#### Register User

Create a new user account.

**Endpoint:** `POST /register`

**Request Body:**
```json
{
  "username": "string (required, min 4 chars, alphanumeric)",
  "password": "string (required, min 6 chars, 1 letter + 1 number)"
}
```

**Success Response (201):**
```json
{
  "message": "User registered successfully"
}
```

**Error Responses:**
- `400` - Username already exists
- `400` - Username and password are required  
- `400` - Invalid username/password format
- `500` - Internal Server Error

**Example:**
```bash
curl -X POST http://localhost:5000/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "password": "password123"
  }'
```

---

#### Login User

Authenticate user and receive JWT token.

**Endpoint:** `POST /auth/login`

**Request Body:**
```json
{
  "username": "string (required)",
  "password": "string (required)"
}
```

**Success Response (200):**
```json
[
  {
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
  }
]
```

**Error Responses:**
- `401` - Invalid password
- `404` - User not found

**Example:**
```bash
curl -X POST http://localhost:5000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe", 
    "password": "password123"
  }'
```

---

### Tasks

All task endpoints require authentication via JWT token.

#### Get User Tasks

Retrieve all tasks for the authenticated user.

**Endpoint:** `GET /get_tasks`

**Headers:**
```http
Authorization: Bearer <jwt-token>
```

**Success Response (200):**
```json
{
  "tasks": [
    {
      "id": "1234567890",
      "title": "Complete project",
      "deadline": "2024-01-15T10:00:00.000Z"
    }
  ]
}
```

**Error Responses:**
- `401` - Unauthorized (invalid/missing token)
- `500` - Internal Server Error

**Example:**
```bash
curl -X GET http://localhost:5000/get_tasks \
  -H "Authorization: Bearer <your-jwt-token>"
```

---

#### Add New Task

Create a new task for the authenticated user.

**Endpoint:** `POST /add_task`

**Headers:**
```http
Authorization: Bearer <jwt-token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "task": {
    "id": "string (required, unique identifier)",
    "title": "string (required, task description)", 
    "deadline": "string (ISO 8601 date format)"
  }
}
```

**Success Response (201):**
```json
{
  "message": "Task added successfully"
}
```

**Error Responses:**
- `400` - Task is required
- `400` - Task already exists (duplicate title)
- `401` - Unauthorized (invalid/missing token)
- `500` - Internal Server Error

**Example:**
```bash
curl -X POST http://localhost:5000/add_task \
  -H "Authorization: Bearer <your-jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "task": {
      "id": "1234567890",
      "title": "Complete project",
      "deadline": "2024-01-15T10:00:00.000Z"
    }
  }'
```

---

#### Delete Task

Remove a task from the authenticated user's list.

**Endpoint:** `DELETE /delete_task`

**Headers:**
```http
Authorization: Bearer <jwt-token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "string (required, exact task title to delete)"
}
```

**Success Response (200):**
```json
{
  "message": "Task deleted successfully"
}
```

**Error Responses:**
- `400` - Task is required
- `404` - Task not found
- `401` - Unauthorized (invalid/missing token)
- `500` - Internal Server Error

**Example:**
```bash
curl -X DELETE http://localhost:5000/delete_task \
  -H "Authorization: Bearer <your-jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project"
  }'
```

---

### Utility Endpoints

#### Test User Endpoint

Retrieve test user information (for debugging).

**Endpoint:** `GET /user_test`

**Success Response (200):**
```json
{
  "username": "testUsername",
  "_id": "507f1f77bcf86cd799439011",
  "password": "hashed_password",
  "tasks": []
}
```

---

## Error Handling

The API uses standard HTTP status codes:

- `200` - Success
- `201` - Created
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (authentication required)
- `404` - Not Found
- `500` - Internal Server Error

Error responses include descriptive messages:

```json
{
  "error": "Descriptive error message",
  "message": "User-friendly error description"
}
```

## Rate Limiting

Currently, no rate limiting is implemented. This should be added for production use.

## Database Schema

### Users Collection

```javascript
{
  _id: ObjectId,
  username: String (unique),
  password: String (hashed with bcrypt), 
  tasks: [
    {
      id: String,
      title: String,
      deadline: Date
    }
  ]
}
```

## Security Notes

- Passwords are hashed using bcrypt
- JWT tokens are signed with a secret key
- CORS is enabled for cross-origin requests
- Input validation is performed on all endpoints
- SQL injection is prevented by using MongoDB queries

## Development

### Running Tests

```bash
# Backend tests (if available)
python -m pytest

# API testing with curl
curl -X GET http://localhost:5000/user_test
```

### Environment Variables

Required environment variables for the backend:

```env
MONGO_CONNECTION_STRING=mongodb://localhost:27017/your-db
SECRET_KEY_JWT=your-secret-key-here
HOST=0.0.0.0
```

## Postman Collection

A Postman collection is recommended for testing these endpoints. Import the following endpoints:

1. Register User - `POST /register`
2. Login User - `POST /auth/login`  
3. Get Tasks - `GET /get_tasks`
4. Add Task - `POST /add_task`
5. Delete Task - `DELETE /delete_task`
6. Test User - `GET /user_test`

Remember to set up environment variables in Postman for the JWT token and base URL.