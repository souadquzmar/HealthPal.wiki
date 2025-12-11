This module enables coordination of medicine delivery, medical equipment availability, and crowdsourced inventory between patients, NGOs, hospitals, pharmacies, and volunteers.

It includes three main components:

1-Medicine Delivery Matching – Patients request critical medications, NGOs/volunteers fulfill them.

2-Equipment Registry – Tracks available medical equipment such as oxygen tanks, wheelchairs, and dialysis machines.

3-Crowdsourced Inventory – Pharmacies, hospitals, and donors list surplus items for distribution.

# Equipment Registry API
## Get All Equipment

Endpoint: GET /equipment
Description: Retrieve all available medical equipment in the system.

### Example Response (200 OK)
[
  {
    "id": 1,
    "name": "Oxygen Tank",
    "type": "Respiratory",
    "location": "Gaza City",
    "provider_name": "Al-Rahma Hospital",
    "contact_info": "0599001122",
    "available": 1
  }
]

### Failure Notes

500 – Database query failed.

## Add New Equipment

Endpoint: POST /equipment
Authorization: Bearer <token> (Role: NGO/Admin)
Description: Register a new equipment item along with provider information.

### Example Request
{
  "name": "Wheelchair",
  "type": "Mobility",
  "location": "Rafah",
  "provider_name": "Medical Aid Center",
  "contact_info": "0599887766"
}

### Example Response (201 Created)
{
  "message": "Equipment added successfully",
  "id": 12
}

### Failure Notes

400 – Missing required fields.
401 – Unauthorized
403 – Forbidden
500 – Internal server error.

## Update Equipment Availability

Endpoint: PUT /equipment/:id
Authorization: Bearer <token> (Role: NGO/Admin)
Description: Updates if equipment is currently available or not.

### Example Request
{
  "available": 0
}

### Example Response (200 OK)
{
  "message": "Equipment availability updated"
}

### Failure Notes

404 – Equipment not found.
401 – Unauthorized
403 – Forbidden
500 – Internal server error.

# Crowdsourced Inventory API
## Get All Inventory Items

Endpoint: GET /inventory
Description: Retrieve all donated items sorted by creation time.

### Example Response (200 OK)
{
  "success": true,
  "count": 3,
  "items": [
    {
      "id": 5,
      "item_name": "Insulin",
      "category": "medicine",
      "quantity": 20,
      "donor_name": "Al-Nour Pharmacy",
      "status": "available"
    }
  ]
}

###  Failure Notes

500 – Internal server error.

## Add Inventory Item

Endpoint: POST /inventory
Authorization: Bearer <token> (Role: NGO/Admin)
Description: Add a new donated medicine/equipment item.

###  Example Request
{
  "item_name": "Surgical Gloves",
  "category": "equipment",
  "quantity": 200,
  "donor_name": "Al-Hayat Hospital"
}

###  Example Response
{
  "message": "Inventory item added successfully",
  "id": 13
}

###  Failure Notes

400 – Missing item name or quantity.
401 – Unauthorized
403 – Forbidden
500 – Database error.

## Update Inventory Item Status

Endpoint: PUT /inventory/:id
Authorization: Bearer <token> (Role: NGO/Admin)
Description: Update status (e.g., available, reserved, distributed).

### Example Request
{
  "status": "distributed"
}

###  Example Response
{
  "message": "Inventory status updated successfully"
}

###  Failure Notes

404 – Item not found.
401 – Unauthorized
403 – Forbidden
500 – Internal server error.

#  Medicine Delivery Matching API
## Get All Medicine Requests

Endpoint: GET /medicines
Description: Retrieve all medicine requests requiring fulfillment.

### Example Response (200 OK)
{
  "success": true,
  "medicines": [
    {
      "id": 1,
      "name": "Panadol",
      "quantity": 2,
      "requester_name": "Alaa",
      "status": "pending"
    }
  ]
}

## Add Medicine Request

Endpoint: POST /medicines
Authorization: Bearer <token> (Role: patient/doctor)
Description: Patient submits a request for critical medication.

###  Example Request
{
  "name": "Insulin",
  "description": "Urgently needed for diabetic patient",
  "quantity": 1,
  "requester_name": "Ahmad",
  "requester_contact": "0599990001"
}

### Example Response
{
  "message": "Medicine request created successfully",
  "id": 21
}

###  Failure Notes

400 – Missing required fields.
401 – Unauthorized
403 – Forbidden
500 – Internal server error.

## Update Medicine Status

Endpoint: PUT /medicines/:id
Authorization: Bearer <token> (Role: NGO/Admin)
Description: NGO/volunteer marks a request as in_progress or fulfilled.

###  Example Request
{
  "status": "fulfilled"
}

###  Example Response
{
  "message": "Medicine status updated successfully"
}

#  Testing Summary
 Testing Tools Used:

Postman Collections

Local MySQL database

Manual boundary and validation tests

Error-handling tests

Route-by-route functional testing

##  What Was Tested

Successful CRUD operations

Missing-field validation

Invalid IDs

Database connection errors

Status updates

#  Results

All API endpoints responded correctly with expected status codes and JSON outputs.