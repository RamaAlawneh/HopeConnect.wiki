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
## API Endpoint Details
# Orphanages Module - HopeConnect Project

# Introduction

This module is responsible for managing orphanage data within the HopeConnect platform. It provides a structured backend interface to create, read, update, and delete orphanage records, as well as retrieve orphanage information optimized for map display.

## Overview

- **Method:** GET  
- **Endpoint:** `/orphanages`  
- **Description:** Retrieve list of all orphanages  
- **Request Body:** None  
- **Success Response:** Array of orphanage objects  
- **Error Response:** 500 Database error  

- **Method:** GET  
- **Endpoint:** `/orphanages/:id`  
- **Description:** Retrieve a specific orphanage by ID  
- **Request Body:** None  
- **Success Response:** Orphanage object  
- **Error Response:** 404 Not found, 500 Database error  

- **Method:** POST  
- **Endpoint:** `/orphanages`  
- **Description:** Create a new orphanage record  
- **Request Body:** JSON with required fields  
- **Success Response:** Created orphanage object with new ID  
- **Error Response:** 400 Validation error, 500 Database error  

- **Method:** PUT  
- **Endpoint:** `/orphanages/:id`  
- **Description:** Update an existing orphanage record  
- **Request Body:** JSON with updated fields  
- **Success Response:** Updated orphanage object  
- **Error Response:** 404 Not found, 400 Validation error, 500 Database error  

- **Method:** DELETE  
- **Endpoint:** `/orphanages/:id`  
- **Description:** Delete an orphanage record by ID  
- **Request Body:** None  
- **Success Response:** Success message  
- **Error Response:** 404 Not found, 500 Database error  

## API Endpoint Details

### GET /orphanages

- **Purpose:** Retrieve all orphanages  
- **Response example:**

```json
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
```

- **Error response example (500):**

```json
{
  "message": "Internal server error"
}
```

### GET /orphanages/:id

- **Purpose:** Retrieve specific orphanage by ID  
- **Request parameters:**  
  - `id` (integer): ID of the orphanage  
- **Response example (200):**

```json
{
  "id": 1,
  "name": "Hope Orphanage",
  "location": "Gaza City",
  "capacity": 50,
  "needs": "Food, Clothes",
  "rating": 4.5
}
```

- **Error response example (404):**

```json
{
  "message": "Orphanage not found"
}
```

- **Error response example (500):**

```json
{
  "message": "Internal server error"
}
```

### POST /orphanages

- **Purpose:** Create new orphanage record  
- **Request body example:**

```json
{
  "name": "New Dawn Orphanage",
  "location": "Khan Yunis",
  "capacity": 40,
  "needs": "Medicines, Food",
  "rating": 4.0
}
```

- **Response example (201):**

```json
{
  "id": 3,
  "name": "New Dawn Orphanage",
  "location": "Khan Yunis",
  "capacity": 40,
  "needs": "Medicines, Food",
  "rating": 4.0
}
```

- **Error response example (400):**

```json
{
  "message": "Invalid input data"
}
```

- **Error response example (500):**

```json
{
  "message": "Internal server error"
}
```

### PUT /orphanages/:id

- **Purpose:** Update existing orphanage record  
- **Request parameters:**  
  - `id` (integer): Orphanage ID to update  
- **Request body example:**

```json
{
  "name": "Hope Orphanage Updated",
  "location": "Gaza City",
  "capacity": 55,
  "needs": "Food, Clothes, Books",
  "rating": 4.6
}
```

- **Response example (200):**

```json
{
  "id": 1,
  "name": "Hope Orphanage Updated",
  "location": "Gaza City",
  "capacity": 55,
  "needs": "Food, Clothes, Books",
  "rating": 4.6
}
```

- **Error response example (400):**

```json
{
  "message": "Invalid input data"
}
```

- **Error response example (404):**

```json
{
  "message": "Orphanage not found"
}
```

- **Error response example (500):**

```json
{
  "message": "Internal server error"
}
```

### DELETE /orphanages/:id

- **Purpose:** Delete orphanage record by ID  
- **Request parameters:**  
  - `id` (integer): Orphanage ID to delete  
- **Response example (200):**

```json
{
  "message": "Orphanage deleted successfully."
}
```

- **Error response example (404):**

```json
{
  "message": "Orphanage not found"
}
```

- **Error response example (500):**

```json
{
  "message": "Internal server error"
}
```

## Test Cases Summary

| Test ID | Description                      | Endpoint           | Method | Input            | Expected Status | Expected Output                    |
|---------|--------------------------------|--------------------|--------|------------------|-----------------|----------------------------------|
| TC1     | Get all orphanages              | /orphanages        | GET    | None             | 200             | JSON array of orphanages          |
| TC2     | Get orphanage by valid ID       | /orphanages/1      | GET    | None             | 200             | Orphanage object                  |
| TC3     | Get orphanage by invalid ID     | /orphanages/999    | GET    | None             | 404             | `{ "message": "Orphanage not found" }` |
| TC4     | Create orphanage with valid data| /orphanages        | POST   | Valid JSON       | 201             | Created orphanage object          |
| TC5     | Create orphanage with invalid data | /orphanages     | POST   | Invalid/missing  | 400             | `{ "message": "Invalid input data" }`  |
| TC6     | Update orphanage with valid data| /orphanages/1      | PUT    | Valid JSON       | 200             | Updated orphanage object          |
| TC7     | Update orphanage invalid ID     | /orphanages/999    | PUT    | Valid JSON       | 404             | `{ "message": "Orphanage not found" }` |
| TC8     | Delete orphanage valid ID       | /orphanages/1      | DELETE | None             | 200             | `{ "message": "Orphanage deleted successfully." }` |
| TC9     | Delete orphanage invalid ID     | /orphanages/999    | DELETE | None             | 404             | `{ "message": "Orphanage not found" }` |
| TC10    | Database failure on any endpoint| Any                | Any    | Any              | 500             | `{ "message": "Internal server error" }` |

## HTTP Status Codes Summary

- **200** - Successful request  
- **201** - Resource created successfully  
- **400** - Bad request (validation error)  
- **404** - Resource not found  
- **500** - Internal server error  

## Notes

- All responses are in JSON format.  
- Validate inputs to avoid 400 errors.  
- Error messages are clear for easy debugging.  
- Currently no authentication; may be added later.  
- Database operations are asynchronous.  
- Orphanage fields include: `name`, `location`, `capacity`, `needs`, and `rating`.
