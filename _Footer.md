# API Documentation


## orphan API Endpoints

| **Method** | **Endpoint**         | **Description**          | **Request Body**                                                                 | **Success Response**         |
|------------|----------------------|---------------------------|----------------------------------------------------------------------------------|-------------------------------|
| GET        | `/api/orphan`        | Get all orphans           | —                                                                                | 200 OK                        |
| GET        | `/api/orphan/:id`    | Get orphan by ID          | —                                                                                | 200 OK or 404 Not Found       |
| POST       | `/api/orphan`        | Create new orphan         | `{ name, age, education_status, health_condition, orphanage_id }`               | 201 Created or 400 Bad Request|
| PUT        | `/api/orphan/:id`    | Update orphan             | `{ name, age, education_status, health_condition }`                              | 200 OK or 400/404             |
| DELETE     | `/api/orphan/:id`    | Delete orphan             | —                                                                                | 200 OK or 404 Not Found       |

## donation API Endpoints

| **Method** | **Endpoint**             | **Description**                   | **Request Body**                                                                                      | **Success Response**           |
|------------|--------------------------|-----------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------|
| GET        | `/api/donation`          | Get all donations                 | —                                                                                                      | 200 OK                        |
| GET        | `/api/donation/:id`      | Get donation by ID                | —                                                                                                      | 200 OK or 404 Not Found       |
| POST       | `/api/donation`          | Create new donation               | `{ amount, donor_name, date, category, orphan_id OR orphanage_id }`                                   | 201 Created or 400 Bad Request|
| PUT        | `/api/donation/:id`      | Update donation                   | `{ amount, donor_name, date, category, orphan_id OR orphanage_id }`                                   | 200 OK or 400/404             |
| DELETE     | `/api/donation/:id`      | Delete donation                   | —                                                                                                      | 200 OK or 404 Not Found       |
| GET        | `/api/donation/export`   | Export donations to Google Sheet  | —                                                                                                      | 200 OK or 500 Export Failed   |

##  volunteer API Endpoints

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

# 🧪 Testing Strategy (Selected Modules)
## 🧒 Orphan Module
✅ GET /api/orphan returns all orphans.

✅ GET /api/orphan/1 returns orphan with ID=1.

❌ GET /api/orphan/9999 returns 404 if orphan not found.

✅ POST /api/orphan with valid data creates orphan.

❌ POST /api/orphan with missing fields returns 400.

✅ PUT /api/orphan/1 updates existing orphan.

❌ PUT /api/orphan/9999 returns 404 if orphan not found.

✅ DELETE /api/orphan/1 deletes orphan.

❌ DELETE /api/orphan/9999 returns 404 if orphan not found.

✅ Manual tested using Postman.

## 💰 Donation Module
✅ GET /api/donations returns all donations.

✅ GET /api/donations/1 returns donation with ID=1.

❌ GET /api/donations/9999 returns 404 if donation not found.

✅ POST /api/donations with valid orphan_id or orphanage_id creates donation.

❌ POST /api/donations with both orphan_id and orphanage_id returns 400.

❌ POST /api/donations with neither orphan_id nor orphanage_id returns 400.

❌ POST /api/donations with invalid orphan_id returns 404.

✅ PUT /api/donations/1 updates donation.

❌ PUT /api/donations/9999 returns 404 if donation not found.

✅ DELETE /api/donations/1 deletes donation.

✅ GET /api/donations/export exports donations to Google Sheet.

✅ Manual tested using Postman.

## 🙋 Volunteer Module
✅ GET /api/volunteer returns all volunteers.

✅ GET /api/volunteer/1 returns volunteer with ID=1.

❌ GET /api/volunteer/9999 returns 404 if not found.

✅ POST /api/volunteer with valid data creates volunteer.

❌ POST /api/volunteer with missing fields returns 400.

✅ PUT /api/volunteer/1 updates volunteer.

❌ PUT /api/volunteer/9999 returns 404 if volunteer not found.

✅ DELETE /api/volunteer/1 deletes volunteer.

❌ DELETE /api/volunteer/9999 returns 404 if volunteer not found.

✅ GET /api/volunteer/by-skill?skill=Education returns volunteers with that skill.

❌ GET /api/volunteer/by-skill without query param returns 400.

✅ POST /api/volunteer/1/assign assigns to request.

✅ GET /api/volunteer/1/requests returns assigned requests.

✅ Manual tested using Postman.






