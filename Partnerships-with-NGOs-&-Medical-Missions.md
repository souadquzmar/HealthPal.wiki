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
  "organization_name": "Global Relief",
  "description": "Medical aid for conflict zones",
  "website": "https://globalrelief.org",
  "contact_email": "info@gr.org",
  "contact_phone": "+1234567890"
}
```
### Response Example (201 Created):
```
json
{
  "ngo_id": 12,
  "message": "NGO registered - pending verification"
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
    "id": 1,
    "organization_name": "HealthAid",
    "description": "Medical support in conflict zones"
    "verified": true

  },
  {
    "id": 2,
    "organization_name": "MedRelief",
    "description": "Mobile clinics and donations"
    "verified": true
  }
]
```
# 2. Mission Management

## 2.1 Mission Scheduling

**Endpoint:** POST /api/ngo/missions

**Role:** Volunteer Doctor / Admin

**Description:** Schedule a medical mission or clinic.

### Request Example:
```
json
{
  "ngo_id": 1,
  "mission_date": "2025-12-15T08:00:00Z",
  "location": "City Center Hospital",
  "description": "Free general checkups"
}
```
### Response Example (201 Created):
```
json
{
  "mission_id": 5,
  "message": "Mission scheduled successfully"
}
```
### Failure Notes:

404 Not Found – NGO not found

500 Internal Server Error – Scheduling failed

## 2.2 Request Mission Appointment

**Endpoint:** POST /api/missions/appointments

**Role:** Patient

**Description:** Patients can request appointments for upcoming missions.

### Request Example:
```
json
{
  "mission_id": 5,
  "patient_id": 3,
  "notes": "Need pediatric consultation"
}
```
### Response Example (201 Created):
```
json
{
  "appointment_id": 7,
  "message": "Appointment request sent"
}
```
## 2.3 Surgical Missions Tracker

**Endpoint:** GET /api/missions

**Role:** Public / Authenticated Users

**Description:** List upcoming missions, surgery camps, and specialist visits.

### Response Example (200 OK):
```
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
```
### Failure Notes:

500 Internal Server Error – Failed to fetch missions