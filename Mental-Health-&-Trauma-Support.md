HealthPal provides mental health resources, counseling, and moderated support groups for patients, especially children and war survivors. This feature allows patients to connect with counselors, join support groups, and participate in anonymous therapy sessions.

# 1. Counseling Services
### 1.1 Get All Counselors

**Endpoint:** GET /api/mental/counselors 
**Role:** Public / Authenticated Users  
**Description:** Retrieve a list of all available counselors.

### Example Response (200 OK)
```json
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
        "specialty": "stress",
        "description": "Specialist in chronic stress and family support",
        "available": 1
    }
]
```
### Failure Notes:

500 Internal Server Error – Database query failure or server error

## 1.2 Book a Counseling Session

**Endpoint:** POST /api/mental/counseling/book

**Role:** Patient.

**Description:** Book a counseling session with a counselor.

### Request Example:
```
json
{
    "session_id": 7,
    "message": "Session booked successfully"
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

**Endpoint:** POST /api/mental/groups

**Role:** Authenticated User

**Description:** Create a new support group.

### Request Example:
```
json
{
  "name": "War Survivors Support",
  "description": "Safe space for trauma survivors"
}
```
### Response Example (201 Created):
```
json
{
    "group_id": 5,
    "message": "Support group created"
}
```
### Failure Notes:
500 – Failed to create group

## 2.2 Get All Support Groups

**Endpoint:** GET /api/mental/groups

**Role:** Public / Authenticated Users

**Description:** Retrieve a list of all available support groups.
### Response Example (200 OK):
```
json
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
500 – Failed to fetch groups

# 3. Group Posts
## 3.1 Create Group Post

**Endpoint:**  POST /api/mental/groups/post

**Role:**  Authenticated User

**Description:**  Post content inside a support group.

### Request Example:
```
json
{
  "group_id": 1,
  "content": "I feel lost after the war..."
}
```
### Response Example (201 Created):
```
json
{
  "post_id": 1
}
```
### Failure Notes:
500 – Failed to create post

## 3.2 Get Group Posts

**Endpoint:** GET /api/mental/groups/:group_id/posts.

**Role:** Public / Authenticated Users.

**Description:** Get all posts for a specific support group.

## Response Example (200 OK):
```
json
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
### Failure Notes:
500 – Failed to fetch posts

# 4. Anonymous Therapy Chat
## 4.1 Start Anonymous Therapy

**Endpoint:** POST /api/mental/therapy/start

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
  "session_id": 11
}
```
### Failure Notes:
404 – Patient not found
500 – Failed to start session

## 4.2 Send Therapy Message

**Endpoint:** POST /api/mental/therapy/message

**Role:** Authenticated User

**Description:** Send a message inside a therapy session.

### Request Example:
```
json
{
  "session_id": 7,
  "message": "I can't sleep after the events..."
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

**Endpoint:** GET /api/mental/therapy/:session_id/messages

**Role:** Authenticated User

**Description:** Retrieve all messages from a specific therapy session.

### Response Example (200 OK):
```
json
[
    {
        "id": 4,
        "sender_role": "patient",
        "message": "I can't sleep after the events...",
        "sent_at": "2025-11-09T19:14:51.000Z"
    }
]
```
### Failure Notes:
 (for all anonymous therapy endpoints):

404 Not Found – Patient or session not found

500 Internal Server Error – Failed to start session or send/fetch messages
