API Endpoints – Users
This section describes the available endpoints for managing users, including registration, authentication, retrieval, update, and deletion.

 POST /api/users/register
Description: Register a new user (Admin, Volunteer, Sponsor)

🔸 Request Body:
json
Copy
Edit
{
  "name": "John Doe",
  "email": "john@example.com",
  "role": "admin",
  "password": "your_password",
  "permissions": ["create_user", "delete_user"]
}
🔹 Validation Rules:
name: required, minimum 3 characters

email: required, must be a valid email

role: required, must be one of admin, volunteer, sponsor

password: required, minimum 6 characters

✅ Authentication:
Not required

🔁 Response:
201 Created with JWT token

400 Bad Request if validation fails

500 Internal Server Error on server issues

 GET /api/users/me
Description: Get the currently authenticated user

✅ Authentication:
Required (JWT token)

🔁 Response:
200 OK with user data

401 Unauthorized if token is missing or invalid

 GET /api/users/:id
Description: Get a user by their ID

✅ Authentication:
Required

🔁 Response:
200 OK with user data

404 Not Found if user doesn't exist

500 Internal Server Error on server issues

PUT /api/users/:id
Description: Update user details by ID

✅ Authentication:
Required
 Requires permission: update_user

🔸 Request Body:
json
Copy
Edit
{
  "name": "Updated Name",
  "email": "updated@example.com",
  "role": "volunteer",
  "permissions": ["read_reports", "edit_profile"]
}
🔁 Response:
200 OK on successful update

400 Bad Request if validation fails

500 Internal Server Error on failure

 DELETE /api/users/:id
Description: Delete a user by ID

✅ Authentication:
Required
 Requires Admin Role

🔁 Response:
200 OK on successful deletion

500 Internal Server Error on failure

