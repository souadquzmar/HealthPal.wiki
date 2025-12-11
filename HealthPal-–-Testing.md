This document explains how the HealthPal system was tested, including API functionality, database consistency, and validation for all major features. It ensures that all modules behave as expected and meet system requirements.

# Test Cases

## Authentication Module
### Registration – Success

Input: Valid patient data  

**Expected:**  
* Status: 201 Created

* JWT returned

* Record created in users & patients

### Registration – Failure (Email Exists)

**Expected:** 
* 409 Conflict

### Login – Success

**Expected:** 
* 200 OK + Token

### Login – Wrong Password

**Expected:** 
* 401 Unauthorized

### Doctor Login While Unverified

**Expected:** 
* 403 Forbidden

## Remote Medical Consultations

### Book Consultation – Success

**Input:** patient_id, doctor_id, time  
**Expected:**

* Status: 201 Created

* Status = pending

* Added to appointments

### Book Consultation – Doctor Already Booked

**Expected:** 
* 409 Conflict

### Book Consultation – Doctor Not Verified

**Expected:** 
* 403 Forbidden

## Consultation Messaging

### Send Message – Success

**Expected:**

* Status: 201 Created

* Stored in consultation_messages

### Send Message – Unauthorized User

* A doctor messaging another doctor’s patient

* A patient messaging a different patient’s doctor

**Expected:** 
* 403 Forbidden

## Consultation Calls

### Start Call – Success

**Expected:**

* Status: 201 Created

* status = active

* Added to consultation_calls

### Start Call – Already Active Call

**Expected:** 
* 400 Bad Request

### End Call – Success

**Expected:**

* Status: 200 OK

* status = ended

## Medical Sponsorship System

### Create Case – Success

**Input:** valid patient with title, description, goal_amount  
**Expected:**

* Status: 201 Created

* Case appears in cases

### Create Case – Missing Required Fields

**Expected:** 
* 400 Bad Request

### Make Donation – Success

**Input:** donor, case_id, type=money, amount>0  
**Expected:**

* Status: 201 Created

* Donation saved

* amount_raised updated

### Make Donation – Failure (Invalid Amount)

**Expected:** 
* 400 Bad Request

### List Cases – Success

**Expected:** 
* 200 OK + count + array

### Get Case By ID – Success

**Expected:**

* Case details

* Related donations list

### Get Case By ID – Not Found

**Expected:** 
* 404 Not Found

## Dashboard & Receipts

### Get Donation Receipt

**Allowed:** Donor, Admin  
**Expected:**

* Receipt data

* issued_at timestamp

### Dashboard Transactions – Role Based

Each role sees only its own data.

**Tested Roles:**

* Admin

* NGO

* Donor

* Patient

**Expected:**
* Correct, role-filtered results.

## Translation Service

### Translate Text – Success

**Input:** valid language code  
**Expected:** translated_text

### Translate Text – Unsupported Language

**Expected:** 400 Bad Request

## Specialties

### Get Specialties – Success

**Expected:**

* Status: 200 OK

* Array of unique specialties

## Health Guides
### Get All Guides – Success

Endpoint: GET /api/health-guides (Public)
Expected:

Status: 200 OK

JSON array of guides

### Failure Notes:

500 – Internal server error

### Get Guide by ID – Success

Endpoint: GET /api/health-guides/:id (Public)
Input: guide_id
Expected:

Status: 200 OK

JSON object of guide

### Failure Notes:

404 – Guide not found

500 – Internal server error

### Create Guide – Success

Endpoint: POST /api/health-guides
Authorization: Bearer Token (Admin only)
Input:

{
  "title": "Nutrition for Children",
  "category": "Nutrition",
  "content": "Healthy diet steps..."
}


Expected:

Status: 201 Created

Guide created in DB

### Failure Notes:

400 – Missing title/content

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Guide – Success

Endpoint: PUT /api/health-guides/:id
Authorization: Bearer Token (Admin only)
Input:

{
  "title": "Updated Guide",
  "content": "Updated steps..."
}


Expected:

Status: 200 OK

Guide updated in DB

### Failure Notes:

404 – Guide not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Delete Guide – Success

Endpoint: DELETE /api/health-guides/:id
Authorization: Bearer Token (Admin only)
Expected:

Status: 200 OK

Guide removed from DB

### Failure Notes:

404 – Guide not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

## Health Alerts
### Get All Alerts – Success

Endpoint: GET /api/health-alerts/alerts (Public)
Expected:

Status: 200 OK

JSON array of alerts

### Failure Notes:

500 – Internal server error

### Get Alert by ID – Success

Endpoint: GET /api/health-alerts/:id (Public)
Input: alert_id
Expected:

Status: 200 OK

JSON object of alert

### Failure Notes:

404 – Alert not found

500 – Internal server error

### Create Alert – Success

Endpoint: POST /api/health-alerts
Authorization: Bearer Token (Admin only)
Input:

{
  "title": "Air Quality Warning",
  "description": "High PM2.5 levels",
  "severity": "medium"
}


Expected:

Status: 201 Created

Alert created in DB

### Failure Notes:

400 – Missing title/description

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Alert – Success

Endpoint: PUT /api/health-alerts/:id
Authorization: Bearer Token (Admin only)
Input:

{
  "is_active": false,
  "closed_at": "2025-12-08T12:00:00Z"
}


Expected:

Status: 200 OK

Alert updated in DB

### Failure Notes:

404 – Alert not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Delete Alert – Success

Endpoint: DELETE /api/health-alerts/:id
Authorization: Bearer Token (Admin only)
Expected:

Status: 200 OK

Alert removed from DB

### Failure Notes:

404 – Alert not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

## Workshops & Webinars
### Get All Workshops – Success

Endpoint: GET /api/workshops (Public)
Expected:

Status: 200 OK

JSON array of workshops

### Failure Notes:

500 – Internal server error

### Get Workshop by ID – Success

Endpoint: GET /api/workshops/:id (Public)
Input: workshop_id
Expected:

Status: 200 OK

JSON object of workshop

### Failure Notes:

404 – Workshop not found

500 – Internal server error

### Create Workshop – Success

Endpoint: POST /api/workshops
Authorization: Bearer Token (Admin only)
Input:

{
  "title": "Maternal Health Session",
  "description": "Prenatal care tips",
  "date": "2025-12-20T14:00:00Z",
  "location": "Community Center",
  "type": "onsite"
}


Expected:

Status: 201 Created

Workshop added in DB

### Failure Notes:

400 – Missing required fields

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Workshop – Success

Endpoint: PUT /api/workshops/:id
Authorization: Bearer Token (Admin only)
Input:

{
  "title": "Updated Maternal Health Session",
  "link": "https://zoom.us/updatedlink"
}


Expected:

Status: 200 OK

Workshop updated in DB

### Failure Notes:

404 – Workshop not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Delete Workshop – Success

Endpoint: DELETE /api/workshops/:id
Authorization: Bearer Token (Admin only)
Expected:

Status: 200 OK

Workshop removed from DB

### Failure Notes:

404 – Workshop not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

## Equipment Registry
### Get All Equipment – Success

Endpoint: GET /api/equipment (Public)
Expected:

Status: 200 OK

JSON array of equipment

### Failure Notes:

500 – Internal server error

### Add Equipment – Success

Endpoint: POST /api/equipment
Authorization: Bearer Token (NGO/Admin only)
Input:

{
  "name": "Wheelchair",
  "type": "Mobility",
  "location": "Rafah",
  "provider_name": "Medical Aid Center",
  "contact_info": "0599887766"
}


Expected:

Status: 201 Created

Equipment added in DB

### Failure Notes:

400 – Missing required fields

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Equipment Availability – Success

Endpoint: PUT /api/equipment/:id
Authorization: Bearer Token (NGO/Admin only)
Input:

{ "available": 0 }


Expected:

Status: 200 OK

Equipment availability updated in DB

### Failure Notes:

404 – Equipment not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

## Crowdsourced Inventory
### Get All Inventory Items – Success

Endpoint: GET /api/inventory (Public)
Expected:

Status: 200 OK

JSON array of inventory items

### Failure Notes:

500 – Internal server error

### Add Inventory Item – Success

Endpoint: POST /api/inventory
Authorization: Bearer Token (NGO/Admin only)
Input:

{
  "item_name": "Surgical Gloves",
  "category": "equipment",
  "quantity": 200,
  "donor_name": "Al-Hayat Hospital"
}


Expected:

Status: 201 Created

Item added in DB

### Failure Notes:

400 – Missing item_name or quantity

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Inventory Status – Success

Endpoint: PUT /api/inventory/:id
Authorization: Bearer Token (NGO/Admin only)
Input:

{ "status": "distributed" }


Expected:

Status: 200 OK

Inventory status updated in DB

### Failure Notes:

404 – Item not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error

## Medicine Delivery Matching
### Get All Medicine Requests – Success

Endpoint: GET /api/medicines (Public)
Expected:

Status: 200 OK

JSON array of medicine requests

### Failure Notes:

500 – Internal server error

### Add Medicine Request – Success

Endpoint: POST /api/medicines
Authorization: Bearer Token (Patient/Doctor only)
Input:

{
  "name": "Insulin",
  "description": "Urgently needed for diabetic patient",
  "quantity": 1,
  "requester_name": "Ahmad",
  "requester_contact": "0599990001"
}


Expected:

Status: 201 Created

Request saved in DB

### Failure Notes:

400 – Missing required fields

401 – Unauthorized

403 – Forbidden

500 – Internal server error

### Update Medicine Status – Success

Endpoint: PUT /api/medicines/:id
Authorization: Bearer Token (NGO/Admin only)
Input:

{ "status": "fulfilled" }


Expected:

Status: 200 OK

Request status updated in DB

### Failure Notes:

404 – Request not found

401 – Unauthorized

403 – Forbidden

500 – Internal server error
