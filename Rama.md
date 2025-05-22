# 📡 API Endpoints – Users

This document provides a detailed reference for all available user-related endpoints in the **HopeConnect API**, including registration, login, profile management, and administrative operations.

---

## Register a New User

**Endpoint:** `POST /api/users/register`  
**Description:** Registers a new user (can be an admin, volunteer, or sponsor).  
**Authentication:**  Not required

**Request Body:**

| Field         | Type     | Required | Description                              |
|---------------|----------|----------|------------------------------------------|
| `name`        | String   | Yes      | Full name of the user                    |
| `email`       | String   | Yes      | Valid email address                      |
| `role`        | String   | Yes      | One of: `admin`, `volunteer`, `sponsor` |
| `password`    | String   | Yes      | Minimum 6 characters                     |
| `permissions` | Array    | Optional | List of allowed actions (for admins)     |

**Example:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "role": "admin",
  "password": "securePassword123",
  "permissions": ["create_user", "delete_user"]
}
```

**Responses:**

- `201 Created`: User registered successfully, returns JWT token.
- `400 Bad Request`: Invalid or missing input.
- `500 Internal Server Error`: Server error.

---

##  Login a User

**Endpoint:** `POST /api/users/login`  
**Description:** Authenticates a user and returns a JWT token.  
**Authentication:**  Not required

**Request Body:**

| Field      | Type   | Required |
|------------|--------|----------|
| `email`    | String | Yes      |
| `password` | String | Yes      |

**Example:**

```json
{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Responses:**

- `200 OK`: Login successful, returns token.
- `401 Unauthorized`: Invalid credentials.

---

##  Get Current User

**Endpoint:** `GET /api/users/me`  
**Description:** Returns information about the currently authenticated user.  
**Authentication:**  Required

**Responses:**

- `200 OK`: Returns user data.
- `401 Unauthorized`: Missing or invalid token.

---

##  Get User by ID

**Endpoint:** `GET /api/users/:id`  
**Description:** Retrieve a specific user's information by ID.  
**Authentication:**  Required

**Parameters:**

- `:id` – The user's unique identifier.

**Responses:**

- `200 OK`: Returns user data.
- `404 Not Found`: No user with the given ID.
- `500 Internal Server Error`: Error retrieving user.

---

##  Update User by ID

**Endpoint:** `PUT /api/users/:id`  
**Description:** Updates an existing user's details.  
**Authentication:**  Required  
 Requires `update_user` permission

**Request Body:**

| Field         | Type     | Required | Description                    |
|---------------|----------|----------|--------------------------------|
| `name`        | String   | Optional | New name                       |
| `email`       | String   | Optional | New email                      |
| `role`        | String   | Optional | admin, volunteer, or sponsor   |
| `permissions` | Array    | Optional | New permission list            |

**Example:**

```json
{
  "name": "Jane Doe",
  "role": "volunteer"
}
```

**Responses:**

- `200 OK`: Update successful.
- `400 Bad Request`: Invalid input.
- `403 Forbidden`: No permission.
- `500 Internal Server Error`: Server error.

---

##  Delete User by ID

**Endpoint:** `DELETE /api/users/:id`  
**Description:** Deletes a user account by their ID.  
**Authentication:**  Required  
 Only Admins

**Responses:**

- `200 OK`: User deleted successfully.
- `403 Forbidden`: Only admins can delete.
- `500 Internal Server Error`: Failed deletion.

---

##  Permissions & Roles

| Role       | Description                             |
|------------|-----------------------------------------|
| `admin`    | Full access, including user management. |
| `volunteer`| Limited to viewing and reporting.       |
| `sponsor`  | Can view sponsored orphans and donate.  |

# Orphanages Module - HopeConnect Project

---

## Introduction

This module manages orphan data within the HopeConnect platform. It provides a structured backend interface to **create, read, update, and delete orphan records**, and to retrieve orphanage information optimized for map display. The module follows a clear MVC-inspired architecture with separated layers for database access, business logic, and routing.

---

## API Endpoints Overview

| Method | Endpoint            | Description                              | Request Body                          | Success Response                         | Error Response                        |
|--------|---------------------|------------------------------------------|-------------------------------------|------------------------------------------|-------------------------------------|
| GET    | `/orphanages/map`   | Retrieve essential orphanage info for map display | None                                | Array of orphanages with id, name, location, needs, rating | 500 Database error                  |
| GET    | `/orphans`          | Retrieve list of all orphans             | None                                | Array of orphan objects                   | 500 Database error                  |
| GET    | `/orphans/:id`      | Retrieve a specific orphan by ID         | None                                | Orphan object                             | 404 Orphan not found <br> 500 DB error |
| POST   | `/orphans`          | Create a new orphan record                | JSON with name, age, education_status, health_condition, orphanage_id | Created orphan object with new ID      | 400 Validation error <br> 500 DB error |
| PUT    | `/orphans/:id`      | Update an existing orphan record          | JSON with updated fields             | Updated orphan object                     | 404 Orphan not found <br> 400 Validation error <br> 500 DB error |
| DELETE | `/orphans/:id`      | Delete an orphan record by ID              | None                                | Success message                          | 404 Orphan not found <br> 500 DB error |

---

## API Endpoint Details
# Orphanages Module - HopeConnect Project

Introduction

This module is responsible for managing orphanage data within the HopeConnect platform. It provides a structured backend interface to create, read, update, and delete orphanage records, as well as retrieve orphanage information optimized for map display.

Overview

Method: GET
Endpoint: /orphanages
Description: Retrieve list of all orphanages
Request Body: None
Success Response: Array of orphanage objects
Error Response: 500 Database error

Method: GET
Endpoint: /orphanages/:id
Description: Retrieve a specific orphanage by ID
Request Body: None
Success Response: Orphanage object
Error Response: 404 Not found, 500 Database error

Method: POST
Endpoint: /orphanages
Description: Create a new orphanage record
Request Body: JSON with required fields
Success Response: Created orphanage object with new ID
Error Response: 400 Validation error, 500 Database error

Method: PUT
Endpoint: /orphanages/:id
Description: Update an existing orphanage record
Request Body: JSON with updated fields
Success Response: Updated orphanage object
Error Response: 404 Not found, 400 Validation error, 500 Database error

Method: DELETE
Endpoint: /orphanages/:id
Description: Delete an orphanage record by ID
Request Body: None
Success Response: Success message
Error Response: 404 Not found, 500 Database error

API Endpoint Details

GET /orphanages
Purpose: Retrieve all orphanages
Response example:
[
  {
    "id": 1,
    "name": "Hope Orphanage",
    "location": "Gaza City",
    "capacity": 50,
    "needs": "Food, Clothes",
    "rating": 4.5
  },
  {
    "id": 2,
    "name": "Sunshine Orphanage",
    "location": "Rafah",
    "capacity": 30,
    "needs": "Books, Clothing",
    "rating": 4.2
  }
]

Error response example (500):
{
  "message": "Internal server error"
}

GET /orphanages/:id
Purpose: Retrieve specific orphanage by ID
Request parameters:
- id (integer): ID of the orphanage
Response example (200):
{
  "id": 1,
  "name": "Hope Orphanage",
  "location": "Gaza City",
  "capacity": 50,
  "needs": "Food, Clothes",
  "rating": 4.5
}
Error response example (404):
{
  "message": "Orphanage not found"
}
Error response example (500):
{
  "message": "Internal server error"
}

POST /orphanages
Purpose: Create new orphanage record
Request body example:
{
  "name": "New Dawn Orphanage",
  "location": "Khan Yunis",
  "capacity": 40,
  "needs": "Medicines, Food",
  "rating": 4.0
}
Response example (201):
{
  "id": 3,
  "name": "New Dawn Orphanage",
  "location": "Khan Yunis",
  "capacity": 40,
  "needs": "Medicines, Food",
  "rating": 4.0
}
Error response example (400):
{
  "message": "Invalid input data"
}
Error response example (500):
{
  "message": "Internal server error"
}

PUT /orphanages/:id
Purpose: Update existing orphanage record
Request parameters:
- id (integer): Orphanage ID to update
Request body example:
{
  "name": "Hope Orphanage Updated",
  "location": "Gaza City",
  "capacity": 55,
  "needs": "Food, Clothes, Books",
  "rating": 4.6
}
Response example (200):
{
  "id": 1,
  "name": "Hope Orphanage Updated",
  "location": "Gaza City",
  "capacity": 55,
  "needs": "Food, Clothes, Books",
  "rating": 4.6
}
Error response example (400):
{
  "message": "Invalid input data"
}
Error response example (404):
{
  "message": "Orphanage not found"
}
Error response example (500):
{
  "message": "Internal server error"
}

DELETE /orphanages/:id
Purpose: Delete orphanage record by ID
Request parameters:
- id (integer): Orphanage ID to delete
Response example (200):
{
  "message": "Orphanage deleted successfully."
}
Error response example (404):
{
  "message": "Orphanage not found"
}
Error response example (500):
{
  "message": "Internal server error"
}

Test Cases Summary

Test ID: TC1
Description: Get all orphanages
Endpoint: /orphanages
Method: GET
Input: None
Expected Status: 200
Expected Output: JSON array of orphanages

Test ID: TC2
Description: Get orphanage by valid ID
Endpoint: /orphanages/1
Method: GET
Input: None
Expected Status: 200
Expected Output: Orphanage object

Test ID: TC3
Description: Get orphanage by invalid ID
Endpoint: /orphanages/999
Method: GET
Input: None
Expected Status: 404
Expected Output: { "message": "Orphanage not found" }

Test ID: TC4
Description: Create orphanage with valid data
Endpoint: /orphanages
Method: POST
Input: Valid orphanage JSON
Expected Status: 201
Expected Output: Created orphanage object

Test ID: TC5
Description: Create orphanage with invalid data
Endpoint: /orphanages
Method: POST
Input: Invalid or missing fields
Expected Status: 400
Expected Output: { "message": "Invalid input data" }

Test ID: TC6
Description: Update orphanage with valid data
Endpoint: /orphanages/1
Method: PUT
Input: Valid updated orphanage JSON
Expected Status: 200
Expected Output: Updated orphanage object

Test ID: TC7
Description: Update orphanage invalid ID
Endpoint: /orphanages/999
Method: PUT
Input: Valid JSON
Expected Status: 404
Expected Output: { "message": "Orphanage not found" }

Test ID: TC8
Description: Delete orphanage valid ID
Endpoint: /orphanages/1
Method: DELETE
Input: None
Expected Status: 200
Expected Output: { "message": "Orphanage deleted successfully." }

Test ID: TC9
Description: Delete orphanage invalid ID
Endpoint: /orphanages/999
Method: DELETE
Input: None
Expected Status: 404
Expected Output: { "message": "Orphanage not found" }

Test ID: TC10
Description: Database failure on orphanage endpoint
Endpoint: Any
Method: Any
Input: Any
Expected Status: 500
Expected Output: { "message": "Internal server error" }

HTTP Status Codes Summary

200 - Successful request
201 - Resource created successfully
400 - Bad request (validation error)
404 - Resource not found
500 - Internal server error

Notes

- All responses are in JSON format.
- Validate inputs to avoid 400 errors.
- Error messages are clear for easy debugging.
- Currently no authentication; may be added later.
- Database operations are asynchronous.
- Orphanage fields include: name, location, capacity, needs, and rating.







