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

# Mental Health Services

HealthPal provides mental health resources, counseling, and moderated support groups for patients, especially children and war survivors. This feature allows patients to connect with counselors, join support groups, and participate in anonymous therapy sessions.

## 1. Counseling Services
### 1.1 Get All Counselors

**Endpoint:** GET /api/mental/counselors

**Role:** Public / Authenticated Users

**Description:** Retrieve a list of all available counselors.

**Expected Response (200 OK):**
```
[
  {
    "id": 1,
    "full_name": "Dr. Ahmed Khalil",
    "specialty": "PTSD",
    "description": "Expert in PTSD, war trauma, and child counseling",
    "available": 1
  },
  {
    "id": 2,
    "full_name": "Admin User",
    "specialty": "Stress",
    "description": "Specialist in chronic stress and family support",
    "available": 1
  }
]
```
### Failure Notes:

500 Internal Server Error – Database query failure or server error

### 1.2 Book a Counseling Session

**Endpoint:** POST /api/mental/counseling/book
**Role:** Patient

**Description:** Book a counseling session with a counselor.

### Request Example:
```
{
  "counselor_id": 1,
  "scheduled_at": "2025-12-15T14:00:00Z",
  "notes": "Need urgent consultation for trauma"
}
```
**Expected Response (201 Created):**
```
{
  "session_id": 5,
  "message": "Session booked successfully"
}
```
### Failure Notes:

404 Not Found – Patient not found

400 Bad Request – Invalid input

500 Internal Server Error – Booking failed

## 2. Support Groups
### 2.1 Create a Support Group

**Endpoint:** POST /api/mental/groups
**Role:** Authenticated User

**Description:** Create a new support group.

**Request Example:**
```
{
  "name": "War Survivors Support",
  "description": "Safe space for trauma survivors"
}
```
Failure Notes:

500 Internal Server Error – Failed to create group

### 2.2 Get All Support Groups

**Endpoint:** GET /api/mental/groups
**Role:** Public / Authenticated Users

**Description:** Retrieve a list of all support groups.

**Expected Response (200 OK):**
```
[
  {
    "id": 1,
    "name": "War Survivors Support",
    "description": "Safe space for trauma survivors",
    "created_at": "2025-11-09T18:28:01.000Z",
    "creator": "Ro'a jedi"
  }
]
```
### Failure Notes:

500 Internal Server Error – Failed to fetch groups

## 3. Group Posts
### 3.1 Create Group Post

**Endpoint:** POST /api/mental/groups/post
**Role:** Authenticated User

**Description:** Post content inside a support group.

** Request Example:**
```
{
  "group_id": 1,
  "content": "I feel lost after the war..."
}
```
**Expected Response (201 Created):**
```
{
  "post_id": 1
}
```

### Failure Notes:

500 Internal Server Error – Failed to create post

### 3.2 Get Group Posts

**Endpoint:** GET /api/mental/groups/:group_id/posts
**Role: **Public / Authenticated Users

**Description:** Get all posts for a specific support group.

**Expected Response (200 OK):**
```
[
  {
    "id": 1,
    "content": "I feel lost after the war...",
    "created_at": "2025-11-09T18:31:00.000Z",
    "full_name": "Ro'a jedi",
    "role": "patient"
  }
]
```

**Failure Notes:**

500 Internal Server Error – Failed to fetch posts

## 4. Anonymous Therapy Chat
### 4.1 Start Anonymous Therapy

**Endpoint:** POST /api/mental/therapy/start
**Role:** Patient

**Description:** Start an anonymous therapy session with a counselor.

**Request Example:**
```
{
  "counselor_id": 1
}
```

**Expected Response (201 Created):**
```
{
  "session_id": 11
}
```

**Failure Notes:**

404 – Patient not found

500 – Failed to start session

### 4.2 Send Therapy Message

**Endpoint:** POST /api/mental/therapy/message
**Role:** Authenticated User

**Description:** Send a message inside a therapy session.

**Request Example:**
```
{
  "session_id": 7,
  "message": "I can't sleep after the events..."
}
```

**Expected Response (200 OK):**
```
{
  "success": true,
  "message": "Message sent"
}
```

**Failure Notes:**

500 – Failed to send message

### 4.3 Get Therapy Messages

**Endpoint:** GET /api/mental/therapy/:session_id/messages
**Role:** Authenticated User

**Description: **Retrieve all messages from a specific therapy session.

**Expected Response (200 OK):**
```
[
  {
    "id": 4,
    "sender_role": "patient",
    "message": "I can't sleep after the events...",
    "sent_at": "2025-11-09T19:14:51.000Z"
  }
]
```

**Failure Notes:**

404 – Patient or session not found

500 – Failed to fetch messages

### NGO & Medical Missions Management

this Feature enables NGOs to register, manage medical missions, and coordinate schedules and notifications. Patients and doctors can interact with missions (schedule requests, offer availability) and receive notifications.

## 1. NGO Management
### 1.1 Get Verified NGOs

**Endpoint:** GET /api/ngo/verified
**Role:** Public / Authenticated Users

**Description:** Retrieve all verified NGOs.

**Expected Response (200 OK):**
```
[
  {
    "id": 1,
    "organization_name": "HealthAid",
    "description": "NGO providing medical support in war zones",
    "website": "https://healthaid.org",
    "contact_email": "contact@healthaid.org",
    "contact_phone": "+970599998888",
    "verified": true
  }
]
```

**Failure Notes:**

500 Internal Server Error – Database query failure or server error

### 1.2 Register NGO

**Endpoint:** POST /api/ngo/register
**Role:** Public

**Description:** Register a new NGO.

**Request Example:**
```
{
  "fullName": "John Doe",
  "email": "john@ngo.org",
  "password": "password123",
  "organization_name": "NewHealth NGO",
  "description": "Providing healthcare to refugees",
  "website": "https://newhealth.org",
  "contact_email": "contact@newhealth.org",
  "contact_phone": "0599990000"
}
```

**Expected Response (201 Created):**
```
{
  "message": "NGO registered successfully",
  "ngo_id": 5,
  "user_id": 12
}
```

**Failure Notes:**

400 Bad Request – Missing required fields

409 Conflict – Email already exists

500 Internal Server Error – Registration failed

### 2. Medical Missions
## 2.1 Create Medical Mission

**Endpoint:** POST /api/ngo/missions
**Role:** Authenticated NGO

**Description:** Create a new medical mission.

**Request Example:**
```
{
  "title": "Free Dental Checkup",
  "description": "Dental camp for children in Gaza",
  "location": "Gaza City",
  "start_date": "2025-12-15T08:00:00Z",
  "end_date": "2025-12-15T16:00:00Z",
  "type": "dental"
}
```

**Expected Response (201 Created):**
```
{
  "mission_id": 10,
  "message": "Mission created"
}
```

**Failure Notes:**

400 Bad Request – NGO not found

500 Internal Server Error – Mission creation failed

## 2.2 Get All Medical Missions

**Endpoint:** GET /api/ngo/missions
**Role:** Public / Authenticated Users

**Description:** Retrieve all medical missions with NGO details.

**Expected Response (200 OK):**
```
[
  {
    "id": 10,
    "ngo_id": 5,
    "title": "Free Dental Checkup",
    "description": "Dental camp for children in Gaza",
    "location": "Gaza City",
    "start_date": "2025-12-15T08:00:00Z",
    "end_date": "2025-12-15T16:00:00Z",
    "type": "dental",
    "created_by": 12,
    "organization_name": "NewHealth NGO"
  }
]
```

**Failure Notes:**

500 Internal Server Error – Failed to fetch missions

## 3. Mission Scheduling
### 3.1 Request Mission Schedule (Patient)

**Endpoint:** POST /api/ngo/missions/schedule/request
**Role: **Patient

**Description:** Patient requests a schedule for a mission.

**Request Example:**
```
{
  "mission_id": 10,
  "scheduled_at": "2025-12-15T10:00:00Z",
  "notes": "Need checkup for child"
}
```

**Expected Response (201 Created):**
```
{
  "schedule_id": 22,
  "message": "Request sent"
}
```

**Failure Notes:**

500 Internal Server Error – Schedule request failed

## 3.2 Offer Doctor Availability

**Endpoint:** POST /api/ngo/missions/schedule/offer
**Role:** Doctor

**Description: **Doctor offers availability for a mission.

**Request Example:**
```
{
  "mission_id": 10,
  "scheduled_at": "2025-12-15T10:00:00Z"
}
```

**Expected Response (201 Created):**
```
{
  "schedule_id": 23,
  "message": "Availability offered"
}
```

**Failure Notes:**

400 Bad Request – Doctor profile not found

500 Internal Server Error – Offer failed

## 4. Mission Notifications
### 4.1 Create Notification

**Endpoint:** POST /api/ngo/missions/:mission_id/notify
**Role: **Authenticated NGO

**Description:** Send a notification to community or participants about a mission.

**Request Example:**
```
{
  "message": "Dental camp starts at 8 AM tomorrow",
  "community_id": 3
}
```

**Expected Response (201 Created):**
```
{
  "notification_id": 11,
  "message": "Notification sent"
}
```

**Failure Notes:**

500 Internal Server Error – Notification failed

### 4.2 Get Mission Notifications

**Endpoint:** GET /api/ngo/missions/:mission_id/notifications
**Role:** Public / Authenticated Users

**Description:** Retrieve all notifications related to a specific mission.

**Expected Response (200 OK):**
```
[
  {
    "id": 11,
    "mission_id": 10,
    "community_id": 3,
    "message": "Dental camp starts at 8 AM tomorrow",
    "sent_at": "2025-12-10T18:00:00.000Z"
  }
]
```

**Failure Notes:**

500 Internal Server Error – Failed to fetch notifications