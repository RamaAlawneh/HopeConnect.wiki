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

# donation API Endpoints

| **Method** | **Endpoint**             | **Description**                   | **Request Body**                                                                                      | **Success Response**           |
|------------|--------------------------|-----------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------|
| GET        | `/api/donation`          | Get all donations                 | —                                                                                                      | 200 OK                        |
| GET        | `/api/donation/:id`      | Get donation by ID                | —                                                                                                      | 200 OK or 404 Not Found       |
| POST       | `/api/donation`          | Create new donation               | `{ amount, donor_name, date, category, orphan_id OR orphanage_id }`                                   | 201 Created or 400 Bad Request|
| PUT        | `/api/donation/:id`      | Update donation                   | `{ amount, donor_name, date, category, orphan_id OR orphanage_id }`                                   | 200 OK or 400/404             |
| DELETE     | `/api/donation/:id`      | Delete donation                   | —                                                                                                      | 200 OK or 404 Not Found       |
| GET        | `/api/donation/export`   | Export donations to Google Sheet  | —                                                                                                      | 200 OK or 500 Export Failed   |

# volunteer API Endpoints

| **Method** | **Endpoint**                         | **Description**                               | **Request Body**                                   | **Success Response**           |
|------------|--------------------------------------|-----------------------------------------------|----------------------------------------------------|-------------------------------|
| GET        | `/api/volunteer`                     | Get all volunteers                            | —                                                  | 200 OK                        |
| GET        | `/api/volunteer/:id`                 | Get volunteer by ID                            | —                                                  | 200 OK or 404 Not Found       |
| POST       | `/api/volunteer`                     | Create new volunteer                           | `{ name, email, phone, skills? }`                  | 201 Created or 400 Bad Request|
| PUT        | `/api/volunteer/:id`                 | Update volunteer                               | `{ name, email, phone, skills? }`                  | 200 OK or 400/404             |
| DELETE     | `/api/volunteer/:id`                 | Delete volunteer                               | —                                                  | 200 OK or 404 Not Found       |
| GET        | `/api/volunteer/by-skill?skill=...`  | Get volunteers by skill (query param)          | —                                                  | 200 OK or 400 Bad Request     |
| POST       | `/api/volunteer/:id/assign`          | Assign volunteer to a request                  | `{ requestId }`                                    | 200 OK                        |
| GET        | `/api/volunteer/:id/requests`        | Get all requests assigned to a volunteer       | —                                                  | 200 OK                        |

