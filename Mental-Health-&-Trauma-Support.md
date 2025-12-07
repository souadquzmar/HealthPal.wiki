# **5. Mental Health & Trauma Support API Documentation**
## **Overview**
HealthPal provides mental health resources, counseling, and moderated support groups for patients, especially children and war survivors. This feature allows patients to connect with counselors, join support groups, and participate in anonymous therapy sessions.

---
## **1. Counseling Services**
### **1.1 Get All Counselors**

**Endpoint:** GET /api/counselors  
**Role:** Public / Authenticated Users  
**Description:** Retrieve a list of all available counselors.

**Example Response (200 OK)**
```json
[
  {
    "id": 1,
    "full_name": "Dr. Alice",
    "specialty": "PTSD",
    "description": "Expert in trauma counseling",
    "available": true
  },
  {
    "id": 2,
    "full_name": "Dr. Bob",
    "specialty": "Grief & Loss",
    "description": "Specialist in grief therapy for children",
    "available": true
  }
]
```
### **Failure Notes:**

500 Internal Server Error – Database query failure or server error

---
## **1.2 Book a Counseling Session**

**Endpoint:** POST /api/counselors/schedule.
**Role:** Patient.
**Description:** Book a one-on-one counseling session with a counselor.

### **Request Example:**

json
{
  "counselor_id": 1,
  "scheduled_at": "2025-12-10T10:00:00Z"
}
Response Example (201 Created):

json
{
  "session_id": 5,
  "message": "Session booked successfully"
}
Failure Notes:

404 Not Found – Patient not found

500 Internal Server Error – Booking failed

2. Support Groups
2.1 Create a Support Group
Create a new support group for specific mental health topics.

Endpoint: POST /api/support-groups

Role: Authenticated User

Request Example:

json
{
  "name": "Chronic Illness Support",
  "description": "A space for patients and families to discuss chronic conditions"
}
Response Example (201 Created):

json
{
  "group_id": 3,
  "message": "Support group created"
}
2.2 Get All Support Groups
Retrieve a list of all available support groups.

Endpoint: GET /api/support-groups

Role: Public / Authenticated Users

Response Example (200 OK):

json
[
  {
    "id": 1,
    "name": "Trauma Recovery",
    "description": "Support for PTSD patients",
    "created_at": "2025-12-01T10:00:00Z",
    "creator": "Dr. Alice"
  }
]
3. Group Posts
3.1 Create a Post
Create a post within a support group.

Endpoint: POST /api/group-posts

Role: Authenticated User

Request Example:

json
{
  "group_id": 1,
  "content": "Today I learned coping techniques for stress."
}
Response Example (201 Created):

json
{
  "post_id": 10
}
3.2 Get Group Posts
Retrieve all posts from a specific support group.

Endpoint: GET /api/group-posts/:group_id

Role: Public / Authenticated Users

Response Example (200 OK):

json
[
  {
    "id": 10,
    "content": "Today I learned coping techniques for stress.",
    "created_at": "2025-12-06T16:30:00Z",
    "full_name": "John Doe",
    "role": "patient"
  }
]
4. Anonymous Therapy Chat
4.1 Start Anonymous Therapy
Start an anonymous therapy session with a counselor.

Endpoint: POST /api/therapy/start

Role: Patient

Request Example:

json
{
  "counselor_id": 1
}
Response Example (201 Created):

json
{
  "session_id": 7
}
4.2 Send Message
Send a message in an ongoing anonymous therapy session.

Endpoint: POST /api/therapy/message

Role: Authenticated User

Request Example:

json
{
  "session_id": 7,
  "message": "I feel stressed today."
}
Response Example (200 OK):

json
{
  "success": true,
  "message": "Message sent"
}
4.3 Get Messages
Retrieve all messages from a specific therapy session.

Endpoint: GET /api/therapy/messages/:session_id

Role: Authenticated User

Response Example (200 OK):

json
[
  {
    "id": 1,
    "sender_role": "patient",
    "message": "I feel stressed today.",
    "sent_at": "2025-12-06T16:30:00Z"
  },
  {
    "id": 2,
    "sender_role": "counselor",
    "message": "Let's discuss coping techniques.",
    "sent_at": "2025-12-06T16:32:00Z"
  }
]
Failure Notes (for all anonymous therapy endpoints):

404 Not Found – Patient or session not found

500 Internal Server Error – Failed to start session or send/fetch messages

Partnerships with NGOs & Medical Missions
Overview
HealthPal integrates with verified NGOs and supports volunteer medical missions to provide aid, mobile clinics, and surgery camps.

5. NGOs
5.1 Get Verified NGOs
Retrieve a list of verified NGOs.

Endpoint: GET /api/ngos

Role: Public / Authenticated Users

Response Example (200 OK):

json
[
  {
    "id": 1,
    "organization_name": "HealthAid",
    "description": "Medical support in conflict zones"
  },
  {
    "id": 2,
    "organization_name": "MedRelief",
    "description": "Mobile clinics and donations"
  }
]
6. Mission Management
6.1 Mission Scheduling
Schedule a medical mission or clinic.

Endpoint: POST /api/missions

Role: Volunteer Doctor / Admin

Request Example:

json
{
  "ngo_id": 1,
  "mission_date": "2025-12-15T08:00:00Z",
  "location": "City Center Hospital",
  "description": "Free general checkups"
}
Response Example (201 Created):

json
{
  "mission_id": 5,
  "message": "Mission scheduled successfully"
}
Failure Notes:

404 Not Found – NGO not found

500 Internal Server Error – Scheduling failed

6.2 Request Mission Appointment
Patients can request appointments for upcoming missions.

Endpoint: POST /api/missions/appointments

Role: Patient

Request Example:

json
{
  "mission_id": 5,
  "patient_id": 3,
  "notes": "Need pediatric consultation"
}
Response Example (201 Created):

json
{
  "appointment_id": 7,
  "message": "Appointment request sent"
}
6.3 Surgical Missions Tracker
List upcoming missions, surgery camps, and specialist visits.

Endpoint: GET /api/missions

Role: Public / Authenticated Users

Response Example (200 OK):

json
[
  {
    "mission_id": 5,
    "ngo_name": "HealthAid",
    "mission_date": "2025-12-15T08:00:00Z",
    "location": "City Center Hospital",
    "description": "Free general checkups"
  }
]
Failure Notes:

500 Internal Server Error – Failed to fetch missions# **5. Mental Health & Trauma Support**

HealthPal provides patients, especially children and war survivors, with mental health resources, counseling, and moderated support groups. This feature allows patients to connect with counselors, join support groups, and participate in anonymous therapy sessions.

---

## 5.1 Get All Counselors

**Endpoint:** GET /api/counselors  
**Role:** Public / Authenticated Users  
**Description:** Retrieve a list of all available counselors.

**Example Response (200 OK)**
```json
[
  {
    "id": 1,
    "full_name": "Dr. Alice",
    "specialty": "PTSD",
    "description": "Expert in trauma counseling",
    "available": true
  },
  {
    "id": 2,
    "full_name": "Dr. Bob",
    "specialty": "Grief & Loss",
    "description": "Specialist in grief therapy for children",
    "available": true
  }
]
```
**Failure Notes:**
500 Internal Server Error – Database query failure or server error.