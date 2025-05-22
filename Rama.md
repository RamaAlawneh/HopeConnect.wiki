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

# 📡 API Endpoints – Sponsors

This document provides a detailed reference for all available sponsor-related endpoints in the **HopeConnect API**, including sponsor registration, profile management, sponsorship operations, and administrative tasks.

---

##  Register a New Sponsor

**Endpoint:** `POST /api/sponsors/register`  
**Description:** Registers a new sponsor account.  
**Authentication:** Not required

**Request Body:**

| Field         | Type     | Required | Description                     |
|---------------|----------|----------|---------------------------------|
| `name`        | String   | Yes      | Full name of the sponsor        |
| `email`       | String   | Yes      | Valid email address             |
| `password`    | String   | Yes      | Minimum 6 characters            |
| `contact`     | String   | Optional | Phone or other contact details  |
| `address`     | String   | Optional | Sponsor's address               |

**Example:**

```json
{
  "name": "Alice Sponsor",
  "email": "alice@example.com",
  "password": "strongPassword123",
  "contact": "+1234567890",
  "address": "123 Sponsor St, City"
}

Responses:
201 Created: Sponsor registered successfully, returns JWT token.
400 Bad Request: Invalid or missing input.
500 Internal Server Error: Server error.














