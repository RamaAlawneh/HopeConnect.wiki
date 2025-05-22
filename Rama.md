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

### GET `/orphanages/map`

- **Purpose:** Retrieve minimal orphanage details for map display.
- **Response example:**

```json
[
  {
    "id": 1,
    "name": "Hope Orphanage",
    "location": "Gaza City",
    "needs": "Food, Clothes",
    "rating": 4.5
  }
]








