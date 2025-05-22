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
<html>
  <body>
    <h1>API Documentation</h1>
    <h2>/api/sponsorships</h2>

    <table border="1" cellspacing="0" cellpadding="8">
      <tr>
        <th>Method</th>
        <th>Endpoint</th>
        <th>Description</th>
        <th>Request Body</th>
        <th>Success Response</th>
      </tr>
      <tr>
        <td>GET</td>
        <td>/api/sponsorships</td>
        <td>Get all sponsorship records</td>
        <td>—</td>
        <td>200 OK</td>
      </tr>
      <tr>
        <td>GET</td>
        <td>/api/sponsorships/:id</td>
        <td>Get sponsorship by ID</td>
        <td>—</td>
        <td>200 OK or 404</td>
      </tr>
      <tr>
        <td>POST</td>
        <td>/api/sponsorships</td>
        <td>Create new sponsorship</td>
        <td>{ sponsor_name, sponsor_contact, amount, start_date, end_date, status, orphan_id }</td>
        <td>201 Created</td>
      </tr>
      <tr>
        <td>PUT</td>
        <td>/api/sponsorships/:id</td>
        <td>Update sponsorship info</td>
        <td>{ ...fields }</td>
        <td>200 OK</td>
      </tr>
      <tr>
        <td>DELETE</td>
        <td>/api/sponsorships/:id</td>
        <td>Delete sponsorship record</td>
        <td>—</td>
        <td>200 OK</td>
      </tr>
    </table>

    <hr>

    <h1>Testing Strategy (Selected Modules)</h1>
    <h2>Sponsorship Module</h2>
    <ul>
      <li> <code inline="">GET /api/sponsorships</code> returns all sponsorships.</li>
      <li> <code inline="">GET /api/sponsorships/3</code> returns sponsorship with ID=3.</li>
      <li> <code inline="">GET /api/sponsorships/999</code> returns 404 if not found.</li>
      <li> <code inline="">POST /api/sponsorships</code> with valid data creates record.</li>
      <li> <code inline="">POST /api/sponsorships</code> with missing required fields returns 400 or 500.</li>
      <li> <code inline="">PUT /api/sponsorships/3</code> updates sponsorship.</li>
      <li> <code inline="">PUT /api/sponsorships/999</code> returns 404 for non-existent ID.</li>
      <li> <code inline="">DELETE /api/sponsorships/3</code> deletes sponsorship.</li>
      <li> <code inline="">DELETE /api/sponsorships/1000</code> returns 404 if ID not found.</li>
      <li> Manual tested using Postman.</li>
    </ul>

    <p><strong>Tools Used:</strong></p>
    <ul>
      <li>Postman for manual testing.</li>
      <li>HTTP response status and body manually verified.</li>
      <li>Test cases designed to handle valid and invalid scenarios.</li>
    </ul>
  </body>
</html>
