HealthPal allows patients and doctors to schedule, manage, and communicate during consultations securely.

# Get All Specialties

Endpoint: GET /specialties  
Role: Public / Authenticated Users  
Description: Retrieve a list of all distinct doctor specialties available in the system.

### Example Response (200 OK)  
{  
  "message": {  
    "specialties": [  
      { "id": 1, "name": "Cardiology" },  
      { "id": 2, "name": "Pediatrics" },  
      { "id": 3, "name": "Neurology" }  
    ]  
  }  
}

### Notes

* Each specialty is assigned a sequential ID for display purposes.

* Specialties with no doctors are not included.

### Failure Notes

* 500 Internal Server Error – Database query failure or server error.

# Booking a Consultation

Endpoint: POST /consultations/book  
Role: Patient  
Description: Book a consultation with a verified doctor at a scheduled time.

### Example Request  
POST /consultations/book  
{  
  "patient_id": 1,  
  "doctor_id": 5,  
  "scheduled_at": "2025-12-10T10:00:00Z",  
  "notes": "Follow-up on previous checkup"  
}  

### Example Response (201 Created)  
{  
  "message": "Consultation booked successfully.",  
  "appointment": {  
    "id": 10,  
    "patient_id": 1,  
    "doctor_id": 5,  
    "scheduled_at": "2025-12-10T10:00:00Z",  
    "status": "pending",  
    "notes": "Follow-up on previous checkup"  
  }  
}

### Notes:

* Doctor must be verified.

* Conflicts with existing appointments return a 409 error.

### Failure Notes

* 400 Bad Request – Missing patient_id, doctor_id, or scheduled_at.

* 403 Forbidden – Doctor is not verified.

* 404 Not Found – Doctor does not exist.

* 409 Conflict – Doctor already has an appointment at the requested time.

# Viewing Consultations
## Patient View

Endpoint: GET /consultations/patient/:id  
Role: Patient  
Description: Retrieve all consultations for a specific patient.  

### Example Response (200 OK)  
{  
  "message": "Consultations retrieved successfully.",  
  "consultations": [  
    {  
      "appointment_id": 10,  
      "scheduled_at": "2025-12-10T10:00:00Z",  
      "status": "pending",  
      "notes": "Follow-up on previous checkup",  
      "doctor_id": 5,  
      "doctor_name": "Dr. Alice",  
      "specialty": "Cardiology"  
    }  
  ]  
}

### Failure Notes

* 400 Bad Request – Missing patient ID.

* 404 Not Found – No consultations found for this patient.

## Doctor View

Endpoint: GET /consultations/doctor/:id  
Role: Doctor  
Description: Retrieve all consultations assigned to a doctor.

### Example Response (200 OK)  
{  
  "message": "Consultations retrieved successfully.",  
  "consultations": [  
    {  
      "appointment_id": 10,  
      "scheduled_at": "2025-12-10T10:00:00Z",  
      "status": "pending",  
      "notes": "Follow-up on previous checkup",  
      "patient_id": 1,  
      "patient_name": "John Doe"  
    }  
  ]  
}

### Failure Notes

* 400 Bad Request – Missing doctor ID.

* 404 Not Found – No consultations found for this doctor.

# Updating Consultation Status

Endpoint: PATCH /consultations/:id/status  
Role: Doctor or Admin  
Description: Update the status of a consultation (confirmed, cancelled, completed).

### Example Request  
PATCH /consultations/10/status  
{  
  "status": "confirmed"  
}

### Example Response (200 OK)  
{  
  "message": "Consultation status updated to 'confirmed' successfully.",  
  "appointment_id": 10,  
  "new_status": "confirmed"  
}

### Notes:

* Doctors can only update their own consultations.

* Past consultations cannot be cancelled.

### Failure Notes

* 400 Bad Request – Invalid status value or trying to cancel past consultation.

* 403 Forbidden – Doctor trying to update consultation not assigned to them.

* 404 Not Found – Consultation does not exist.

# Messaging in Consultations
## Send a Message

Endpoint: POST /messages/send  
Role: Patient or Doctor

### Example Request  
POST /messages/send  
{  
  "consultation_id": 10,  
  "message": "I have some questions about my medication."  
}

### Example Response (201 Created)  
{  
  "message": "Message sent successfully.",  
  "data": {  
    "id": 1,  
    "consultation_id": 10,  
    "sender_role": "patient",  
    "message": "I have some questions about my medication.",  
    "sent_at": "2025-12-06T16:30:00Z"  
  }  
}

### Failure Notes

* 400 Bad Request – Missing consultation ID or message.

* 403 Forbidden – User not part of the consultation.

* 404 Not Found – Consultation does not exist.

## Get Messages

Endpoint: GET /messages/:consultationId  
Role: Patient or Doctor

### Example Response (200 OK)  
{  
  "consultation_id": 10,  
  "total_messages": 2,  
  "messages": [  
    {  
      "id": 1,  
      "sender_role": "patient",  
      "message": "I have some questions about my medication.",  
      "sent_at": "2025-12-06T16:30:00Z"  
    },  
    {  
      "id": 2,  
      "sender_role": "doctor",  
      "message": "Sure, let's discuss them during the consultation.",  
      "sent_at": "2025-12-06T16:32:00Z"  
    }  
  ]  
}

### Failure Notes

* 403 Forbidden – User not part of the consultation.

* 404 Not Found – Consultation does not exist.

# Starting and Ending Calls
## Start a Call

Endpoint: POST /call/start  
Role: Patient or Doctor

### Example Request  
POST /call/start  
{  
  "consultation_id": 10  
}

### Example Response (201 Created)  
{  
  "message": "Call started successfully.",  
  "data": {  
    "id": 1,  
    "consultation_id": 10,  
    "started_by": "doctor",  
    "started_at": "2025-12-06T16:35:00Z",  
    "status": "active"  
  }  
}

### Failure Notes

* 400 Bad Request – Missing consultation ID or there’s already an active call.

* 404 Not Found – Consultation not found.

## End a Call

Endpoint: PATCH /call/end/:id  
Role: Patient or Doctor  

### Example Response (200 OK)  
{  
  "message": "Call ended successfully.",  
  "data": {  
    "id": 1,  
    "consultation_id": 10,  
    "started_by": "doctor",  
    "started_at": "2025-12-06T16:35:00Z",  
    "ended_at": "2025-12-06T16:50:00Z",  
    "status": "ended"  
  }  
}

### Failure Notes

* 400 Bad Request – Call is already ended.

* 404 Not Found – Call does not exist.

# Text Translation in Consultations

Endpoint: POST /translate  
Role: Authenticated Users

### Example Request  
POST /translate  
{  
  "text": "Hello, how are you?",  
  "target_language": "ar"  
}

### Example Response (200 OK)  
{  
  "translated_text": "مرحبا، كيف حالك؟",  
  "detected_language": "auto"  
}

### Notes:

* Supports real-time translation of consultation messages.

* target_language must be a supported language code.

### Failure Notes

* 400 Bad Request – Missing text or target_language, or unsupported language.

* 500 Internal Server Error – Translation service failed.