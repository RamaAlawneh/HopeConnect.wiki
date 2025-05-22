# API Documentation
## /api/orphan


# orphan API Endpoints

| **Method** | **Endpoint**         | **Description**          | **Request Body**                                                                 | **Success Response**         |
|------------|----------------------|---------------------------|----------------------------------------------------------------------------------|-------------------------------|
| GET        | `/api/orphan`        | Get all orphans           | —                                                                                | 200 OK                        |
| GET        | `/api/orphan/:id`    | Get orphan by ID          | —                                                                                | 200 OK or 404 Not Found       |
| POST       | `/api/orphan`        | Create new orphan         | `{ name, age, education_status, health_condition, orphanage_id }`               | 201 Created or 400 Bad Request|
| PUT        | `/api/orphan/:id`    | Update orphan             | `{ name, age, education_status, health_condition }`                              | 200 OK or 400/404             |
| DELETE     | `/api/orphan/:id`    | Delete orphan             | —                                                                                | 200 OK or 404 Not Found       |


