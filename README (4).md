# Flask REST API - User Management

A simple REST API built with Flask for managing users. This API provides full CRUD (Create, Read, Update, Delete) operations for user management with in-memory data storage.

## Features

- **GET** all users
- **GET** a specific user by ID
- **POST** create a new user
- **PUT** update an existing user
- **DELETE** remove a user
- In-memory data storage
- JSON request/response format
- Error handling with appropriate HTTP status codes

## Requirements

- Python 3.6+
- Flask

## Installation

1. Clone or download this repository
2. Install the required dependencies:
   ```bash
   pip install flask
   ```

## Usage

### Starting the Server

Run the application:
```bash
python REST_API.py
```

The server will start on `http://localhost:5000` with debug mode enabled.

### API Endpoints

#### 1. Get All Users
- **URL:** `/users`
- **Method:** `GET`
- **Response:** JSON object containing all users
- **Status Code:** `200 OK`

**Example:**
```bash
curl -X GET http://localhost:5000/users
```

#### 2. Get User by ID
- **URL:** `/users/<user_id>`
- **Method:** `GET`
- **Response:** JSON object of the specific user
- **Status Codes:** 
  - `200 OK` - User found
  - `404 Not Found` - User doesn't exist

**Example:**
```bash
curl -X GET http://localhost:5000/users/1
```

#### 3. Create New User
- **URL:** `/users`
- **Method:** `POST`
- **Content-Type:** `application/json`
- **Required Fields:** `name`, `email`
- **Response:** JSON object of the created user
- **Status Codes:**
  - `201 Created` - User successfully created
  - `400 Bad Request` - Invalid or missing data

**Example:**
```bash
curl -X POST http://localhost:5000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com"}'
```

#### 4. Update User
- **URL:** `/users/<user_id>`
- **Method:** `PUT`
- **Content-Type:** `application/json`
- **Optional Fields:** `name`, `email`
- **Response:** JSON object of the updated user
- **Status Codes:**
  - `200 OK` - User successfully updated
  - `404 Not Found` - User doesn't exist
  - `400 Bad Request` - Invalid data

**Example:**
```bash
curl -X PUT http://localhost:5000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe", "email": "jane@example.com"}'
```

#### 5. Delete User
- **URL:** `/users/<user_id>`
- **Method:** `DELETE`
- **Response:** JSON confirmation message
- **Status Codes:**
  - `200 OK` - User successfully deleted
  - `404 Not Found` - User doesn't exist

**Example:**
```bash
curl -X DELETE http://localhost:5000/users/1
```

## Response Format

### Success Response
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com"
}
```

### Error Response
```json
{
  "error": "User not found"
}
```

### Delete Success Response
```json
{
  "message": "User deleted"
}
```

## Data Structure

Each user object contains:
- `id` (integer): Auto-generated unique identifier
- `name` (string): User's full name
- `email` (string): User's email address

## Testing the API

You can test the API using various tools:

### Using curl (Command Line)
See the examples above for each endpoint.

### Using Postman
1. Import the endpoints into Postman
2. Set the base URL to `http://localhost:5000`
3. Configure headers and request bodies as needed

### Using Python requests
```python
import requests

# Get all users
response = requests.get('http://localhost:5000/users')
print(response.json())

# Create a user
user_data = {"name": "John Doe", "email": "john@example.com"}
response = requests.post('http://localhost:5000/users', json=user_data)
print(response.json())
```

