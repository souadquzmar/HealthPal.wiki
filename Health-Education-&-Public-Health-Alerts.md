This module provides community health awareness features including localized health guides, public health alerts, and workshops/webinars.
It enables users, health professionals, and NGOs to access educational content, receive real-time alerts, and participate in training sessions.

#  Health Guides API
## Get All Guides

Endpoint: GET /guides
Description: Retrieve all health guides in the system.

### Example Response
{
  "success": true,
  "count": 2,
  "guides": [
    {
      "id": 1,
      "title": "First Aid Basics",
      "category": "First Aid",
      "content": "Step by step guide...",
      "created_at": "2025-12-07T22:00:00Z"
    }
  ]
}
### Failure Notes

500 – Internal server error

## Get Guide by ID

Endpoint: GET /guides/:id
Description: Retrieve a single guide by ID.

###  Example Response
{
  "success": true,
  "guide": {
    "id": 1,
    "title": "First Aid Basics",
    "category": "First Aid",
    "content": "Step by step guide...",
    "created_at": "2025-12-07T22:00:00Z"
  }
}

###  Failure Notes

404 – Guide not found

500 – Internal server error

## Create Guide

Endpoint: POST /guides
Authorization: Bearer <token> (Admin only)
Description: Add a new health guide.

###  Example Request
{
  "title": "Nutrition for Children",
  "category": "Nutrition",
  "content": "Healthy diet steps..."
}

### Example Response
{
  "message": "Guide created",
  "id": 5
}

###  Failure Notes

400 – Missing title or content
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Update Guide

Endpoint: PUT /guides/:id
Authorization: Bearer <token> (Admin only)
Description: Update an existing guide.

###  Example Request
{
  "title": "Updated Nutrition Guide",
  "content": "Updated steps..."
}

###  Example Response
{
  "message": "Guide updated"
}

###  Failure Notes

404 – Guide not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Delete Guide

Endpoint: DELETE /guides/:id
Authorization: Bearer <token> (Admin only)
Description: Remove a guide from the system.

###  Example Response
{
  "message": "Guide deleted"
}

###  Failure Notes

404 – Guide not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

# Public Health Alerts API
## Get All Alerts

Endpoint: GET /alerts/alerts
Description: Retrieve all active and past health alerts.

###  Example Response
{
  "success": true,
  "count": 2,
  "alerts": [
    {
      "id": 1,
      "title": "Flu Outbreak in Gaza",
      "description": "High flu cases reported...",
      "severity": "high",
      "is_active": true,
      "created_at": "2025-12-07T10:00:00Z",
      "closed_at": null
    }
  ]
}

###  Failure Notes

500 – Internal server error

## Get One Alert

Endpoint: GET /alerts/:id

###  Example Response
{
  "success": true,
  "alert": {
    "id": 1,
    "title": "Flu Outbreak",
    "description": "High flu cases...",
    "severity": "high",
    "is_active": true,
    "closed_at": null
  }
}

###  Failure Notes

404 – Alert not found

500 – Internal server error

## Create Alert

Endpoint: POST /alerts
Authorization: Bearer <token> (Admin only)
Description: Add a new public health alert.

###  Example Request
{
  "title": "Air Quality Warning",
  "description": "High PM2.5 levels",
  "severity": "medium"
}

### Example Response
{
  "message": "Alert created",
  "id": 3
}

###  Failure Notes

400 – Missing title or description
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Update Alert

Endpoint: PUT /alerts/:id
Authorization: Bearer <token> (Admin only)
Description: Update an existing alert.

###  Example Request
{
  "is_active": false,
  "closed_at": "2025-12-08T12:00:00Z"
}

###  Example Response
{
  "message": "Alert updated"
}

###  Failure Notes

404 – Alert not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Delete Alert

Endpoint: DELETE /alerts/:id
Authorization: Bearer <token> (Admin only)

###  Example Response
{
  "message": "Alert deleted"
}

###  Failure Notes

404 – Alert not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

#  Workshops & Webinars API
## Get All Workshops

Endpoint: GET /workshops

###  Example Response
[
  {
    "id": 1,
    "title": "Diabetes Awareness Webinar",
    "description": "Managing blood sugar levels",
    "date": "2025-12-15T10:00:00Z",
    "location": "Online",
    "type": "online",
    "link": "https://zoom.us/abcd"
  }
]

###  Failure Notes

500 – Internal server error

## Get One Workshop

Endpoint: GET /workshops/:id

### Example Response
{
  "id": 1,
  "title": "Diabetes Awareness Webinar",
  "description": "Managing blood sugar levels",
  "date": "2025-12-15T10:00:00Z",
  "location": "Online",
  "type": "online",
  "link": "https://zoom.us/abcd"
}

###  Failure Notes

404 – Workshop not found

500 – Internal server error

## Create Workshop

Endpoint: POST /workshops
Authorization: Bearer <token> (Admin only)
###  Example Request
{
  "title": "Maternal Health Session",
  "description": "Prenatal care tips",
  "date": "2025-12-20T14:00:00Z",
  "location": "Community Center",
  "type": "onsite"
}

###  Example Response
{
  "message": "Workshop created",
  "id": 4
}

###  Failure Notes

400 – Missing required fields
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Update Workshop

Endpoint: PUT /workshops/:id
Authorization: Bearer <token> (Admin only)
### Example Request
{
  "title": "Updated Maternal Health Session",
  "link": "https://zoom.us/updatedlink"
}

### Example Response
{
  "message": "Workshop updated"
}

###  Failure Notes

404 – Workshop not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

## Delete Workshop

Endpoint: DELETE /workshops/:id
Authorization: Bearer <token> (Admin only)
###  Example Response
{
  "message": "Workshop deleted"
}

###  Failure Notes

404 – Workshop not found
401 – Unauthorized
403 – Forbidden
500 – Internal server error

#  Testing Summary

Postman: CRUD tests for guides, alerts, workshops.

Validation tests: Required fields, invalid IDs.

Functional tests: Verify ordering by date/ID, update & delete operations.

# Results:
 All endpoints work as expected with correct responses.