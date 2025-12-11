HealthPal integrates with verified NGOs and supports volunteer medical missions to provide aid, mobile clinics, and surgery camps.

# 1.NGOs
## 1.1 Register NGO
**Endpoint:** POST /api/ngo/ngos/register

**Role:** Public / Authenticated Users
Allowed Roles: Any logged-in user

**Description:** Retrieve a list of verified NGOs.

### Request Example:
```
json
{
  "fullName": "Jerusalem Health Aid",
  "email": "JerusalemHealt@aid.org",
  "password": "Ngo1234!",
  "organization_name": "Jerusalem Health Aid",
  "description": "Help Jerusalem",
  "website": "nablus.org",
  "contact_email": "contact@Jerusalem.org",
  "contact_phone": "+970599123456"
}


```
### Response Example (201 Created):
```
json
{
    "message": "NGO registered successfully",
    "ngo_id": 14,
    "user_id": 22
}

```
## 1.2 Get Verified NGOs

**Endpoint:** GET /api/ngo/nogs

**Role:** Public / Authenticated Users

**Description:** Retrieve a list of verified NGOs.

### Response Example (200 OK):
```
json
[
    {
        "id": 14,
        "organization_name": "Jerusalem Health Aid",
        "description": "Help Jerusalem",
        "website": "nablus.org",
        "contact_email": "contact@Jerusalem.org",
        "contact_phone": "+970599123456",
        "verified": 1
    }
]
```
# 2. Mission Management

## 2.1 Mission Scheduling

**Endpoint:** POST /api/ngo/missions

**Role:** Authorization

**Description:** Schedule a medical mission or clinic.

### Request Example:
```
json
{
  "title": "Eye Surgery Camp - Gaza",
  "description": "Free eye surgeries for war victims",
  "location": "Gaza City",
  "start_date": "2025-11-20",
  "end_date": "2025-11-25",
  "type": "surgery_camp"
}
```
### Response Example (201 Created):
```
json
{
    "mission_id": 4,
    "message": "Mission created"
}
```
### Failure Notes:

404 Not Found – NGO not found

500 Internal Server Error – Scheduling failed

## 2.2 GET all NGO Missions

**Endpoint:** POST /api/ngo/missions

**Role:** Public / Authenticated Users

**Description:** List all the missions

### Response Example (200 OK):
```
json
[{
        "id": 1,
        "ngo_id": 1,
        "title": "Eye Surgery Camp - Gaza",
        "description": "Free eye surgeries for war victims",
        "location": "Gaza City",
        "start_date": "2025-11-19T22:00:00.000Z",
        "end_date": "2025-11-24T22:00:00.000Z",
        "type": "surgery_camp",
        "status": "planned",
        "created_by": 13,
        "created_at": "2025-11-09T20:28:25.000Z",
        "organization_name": "Red Crescent"
    }
]
```
## 2.3 Request Mission Appointment

**Endpoint:** POST /api/ngo/missions/schedule/request

**Role:** Patient

**Description:** Patients can request appointments for upcoming missions.

### Request Example:
```
json
{
  "mission_id": 1,
  "scheduled_at": "2025-11-20 10:00:00",
  "notes": "Need cataract surgery for my mother"
}
```
### Response Example (201 Created):
```
json
{
    "schedule_id": 1,
    "message": "Request sent"
}
```
## 2.4 Schedule Offer

**Endpoint:** GET /api/ngo/missions/schedule/offer

**Role:** Public / Authenticated Users

### Request Example:
```
json
{
  "mission_id": 1,
  "scheduled_at": "2025-12-15T10:00:00"
}
```

### Response Example (201 Created):
```
json
[
  {
  "schedule_id": 123,   
  "message": "Availability offered"
}
]
```
### Failure Notes:
**Status:** 404 Not Found
```
**Body:**

{
  "message": "Doctor profile not found"
}
```
**Reason:** The user_id in the JWT is not linked to any record in the doctors table.

**Status:** 403 Forbidden
```
Body:

{
  "message": "Access denied. Requires role: doctor"
}
```


**Reason:** The JWT contains a role other than doctor.

**Status:** 500 Internal Server Error
```

**Body:**

{
  "message": "Error offering availability",
  "error": "<server error message>"
}

```
**Reason:** Any issue with the database or server logic.

## 2.5 Create Mission Notification

**Endpoint:** GET /api/ngo/missions/1/notify

**Role:** Public / Authenticated Users

### Request Example:
```
json
{
  "message": "Free eye surgery for Gaza citizens",
  "community_id": 2
}
```

## Response Example :
## Possible Responses
###  1. Success
**Status:** 201 Created
**Body:**
```
{
  "notification_id": 45,
  "message": "Notification sent"
}
```

###  2. Mission not found or not accessible

**Status:** 400 Bad Request or 403 Forbidden

**Body:**
```

{
  "message": "Cannot send notification: Mission not found or you are not authorized"
}
```

###  3. Server / DB error

**Status:** 500 Internal Server Error

**Body:**
```

{
  "message": "Error sending notification",
  "error": "<server error message>"
}
```
## 2.6 Get Mission Notifications
**Endpoint:** Get /api/ngo/missions/1/notifications
**Role:** Authorization

## Possible Responses
### 1. Success

**Status:** 200 OK

**Body:**
```
[
  {
    "id": 45,
    "mission_id": 1,
    "community_id": 2,
    "message": "Free eye surgery for Gaza citizens",
    "sent_at": "2025-12-11T14:20:00.000Z"
  },
  {
    "id": 44,
    "mission_id": 1,
    "community_id": null,
    "message": "General mission notification",
    "sent_at": "2025-12-10T10:00:00.000Z"
  }
]
```

Returns a list of all notifications for the specified mission, ordered by sent_at descending.

###  2. Mission not found

**Status:** 404 Not Found

**Body:**
```
{
  "message": "Mission not found"
}
```
### 3. Server / DB error

**Status:** 500 Internal Server Error

**Body:**
```
{
  "message": "Error fetching notifications",
  "error": "<server error message>"
}
```
