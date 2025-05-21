Welcome to the HopeConnect wiki!
POST /api/orphans
Request Body:
{
  "name": "Zaina Fatayer",
  "age": 10,
  "education_status": "Grade 5",
  "health_condition": "Healthy",
  "orphanage_id": 2
}

Responses:
- 201 Created: Successfully added orphan
- 400 Bad Request: Missing fields
