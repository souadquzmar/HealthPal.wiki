HealthPal provides mental health resources, counseling, and moderated support groups for patients, especially children and war survivors. This feature allows patients to connect with counselors, join support groups, and participate in anonymous therapy sessions.

# 1. Counseling Services
### 1.1 Get All Counselors

**Endpoint:** GET /api/counselors  
**Role:** Public / Authenticated Users  
**Description:** Retrieve a list of all available counselors.

### Example Response (200 OK)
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
### Failure Notes:

500 Internal Server Error – Database query failure or server error

## 1.2 Book a Counseling Session

**Endpoint:** POST /api/counselors/schedule.

**Role:** Patient.

**Description:** Book a counseling session with a counselor.

### Request Example:
```
json
{
  "counselor_id": 1,
  "scheduled_at": "2025-12-10T10:00:00Z"
}
```
### Response Example (201 Created):
```
json
{
  "session_id": 5,
  "message": "Session booked successfully"
}
```
### Failure Notes:

404 Not Found – Patient not found

500 Internal Server Error – Booking failed

# 2. Support Groups
## 2.1 Create a Support Group

**Endpoint:** POST /api/support-groups

**Role:** Authenticated User

**Description:** Create a new support group.

### Request Example:
```
json
{
  "name": "Chronic Illness Support",
  "description": "A space for patients and families to discuss chronic conditions"
}
```
### Response Example (201 Created):
```
json
{
  "group_id": 3,
  "message": "Support group created"
}
```
### Failure Notes:
500 – Failed to create group

## 2.2 Get All Support Groups

**Endpoint:** GET /api/support-groups

**Role:** Public / Authenticated Users

**Description:** Retrieve a list of all available support groups.
### Response Example (200 OK):
```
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
```
### Failure Notes:
500 – Failed to fetch groups

# 3. Group Posts
## 3.1 Create Group Post

**Endpoint:**  POST /api/group-posts

**Role:**  Authenticated User

**Description:**  Post content inside a support group.

### Request Example:
```
json
{
  "group_id": 1,
  "content": "Today I learned coping techniques for stress."
}
```
### Response Example (201 Created):
```
json
{
  "post_id": 10
}
```
### Failure Notes:
500 – Failed to create post

## 3.2 Get Group Posts

**Endpoint:** GET /api/group-posts/:group_id.

**Role:** Public / Authenticated Users.

**Description:** Get all posts for a specific support group.

## Response Example (200 OK):
```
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
```
### Failure Notes:
500 – Failed to fetch posts

# 4. Anonymous Therapy Chat
## 4.1 Start Anonymous Therapy

**Endpoint:** POST /api/therapy/start

**Role:** Patient

**Description:** Start an anonymous therapy session with a counselor.

### Request Example:
```
json
{
  "counselor_id": 1
}
```
### Response Example (201 Created):
```
json
{
  "session_id": 7
}
```
### Failure Notes:
404 – Patient not found
500 – Failed to start session

## 4.2 Send Therapy Message

**Endpoint:** POST /api/therapy/message

**Role:** Authenticated User

**Description:** Send a message inside a therapy session.

### Request Example:
```
json
{
  "session_id": 7,
  "message": "I feel stressed today."
}
```
### Response Example (200 OK):
```
json
{
  "success": true,
  "message": "Message sent"
}
```
### Failure Notes:
500 – Failed to send message

## 4.3 Get Therapy Messages

**Endpoint:** GET /api/therapy/messages/:session_id

**Role:** Authenticated User

**Description:** Retrieve all messages from a specific therapy session.

### Response Example (200 OK):
```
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
```
### Failure Notes:
 (for all anonymous therapy endpoints):

404 Not Found – Patient or session not found

500 Internal Server Error – Failed to start session or send/fetch messages
