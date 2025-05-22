# API Documentation
## /api/orphan


| **Method** | **Endpoint**         | **Description**          | **Request Body**                                                                 | **Success Response**         |
|------------|----------------------|---------------------------|----------------------------------------------------------------------------------|-------------------------------|
| GET        | `/api/orphans`       | Get all orphans           | —                                                                                | 200 OK                        |
| GET        | `/api/orphans/:id`   | Get orphan by ID          | —                                                                                | 200 OK or 404 Not Found       |
| POST       | `/api/orphans`       | Create new orphan         | `{ name, age, education_status, health_condition, orphanage_id }`               | 201 Created or 400 Bad Request|
| PUT        | `/api/orphans/:id`   | Update orphan             | `{ name, age, education_status, health_condition }`                              | 200 OK or 400/404             |
| DELETE     | `/api/orphans/:id`   | Delete orphan             | —            