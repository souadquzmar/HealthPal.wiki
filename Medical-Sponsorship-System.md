HealthPal allows patients to create medical cases, donors to contribute, and NGOs to coordinate funding for treatments.

# Listing All Cases

Endpoint: GET /cases  
Role: Authenticated Users  
Description: Retrieve all active and past medical cases, with patient details.  

### Example Response (200 OK)  
{  
  "success": true,  
  "count": 2,  
  "cases": [  
    {  
      "id": 1,  
      "title": "Cancer Treatment",  
      "description": "Treatment for leukemia",  
      "category": "Oncology",  
      "location": "Gaza",  
      "goal_amount": 5000,  
      "amount_raised": 1500,  
      "status": "active",  
      "created_at": "2025-12-01T10:00:00Z",  
      "updated_at": "2025-12-05T12:00:00Z",  
      "patient_name": "John Doe"  
    }  
  ]  
}

### Failure Notes

* 500 Internal Server Error – Database issues or server failure.

# Get Case by ID

Endpoint: GET /cases/:id  
Role: Authenticated Users  
Description: Retrieve a single case with details and associated donations.  

### Example Response (200 OK)  
{ 
  "success": true,  
  "case": {  
    "id": 1,  
    "title": "Cancer Treatment",  
    "description": "Treatment for leukemia",  
    "patient_name": "John Doe"  
  },  
  "donations": [  
    {  
      "donor_name": "Alice Smith",  
      "amount": 500,  
      "status": "completed",  
      "created_at": "2025-12-02T09:00:00Z"  
    }  
  ]  
}

### Failure Notes

* 404 Not Found – Case does not exist.

* 500 Internal Server Error – Server failure.

# Create a Case

Endpoint: POST /cases/create  
Role: Patient  
Description: Create a new medical case to request donations.

### Example Request  
POST /cases/create  
{  
  "title": "Dialysis Treatment",  
  "description": "Requires regular dialysis",  
  "category": "Nephrology",  
  "location": "Ramallah",  
  "goal_amount": 3000  
}

### Example Response (201 Created)  
{  
  "message": "Case created successfully.",  
  "case_id": 5  
}

### Notes

* Only authenticated patients can create cases.

* goal_amount, title, and description are mandatory.

### Failure Notes

* 400 Bad Request – Missing required fields or patient record not found.

* 500 Internal Server Error – Database/server error.

# Update a Case

Endpoint: PATCH /cases/:id/update  
Role: Patient (Owner of Case)  
Description: Update a case's title, description, or status.

### Example Request  
PATCH /cases/5/update  
{  
  "status": "inactive",  
  "description": "Treatment postponed"  
}

### Example Response (200 OK)  
{  
  "message": "Case updated successfully."  
}

### Failure Notes

* 403 Forbidden – Attempting to update a case that does not belong to the patient.

* 500 Internal Server Error – Server or database failure.

# Make a Donation

Endpoint: POST /donations  
Role: Donor  
Description: Donate to a case or an NGO.

### Example Request
POST /donations  
{  
  "case_id": 1,  
  "type": "money",  
  "amount": 200  
}

### Example Response (201 Created)  
{  
  "message": "Donation recorded successfully.",  
  "donor_id": 3,  
  "case_id": 1  
}

### Failure Notes

* 400 Bad Request – Missing case_id or type, or invalid donation amount.

* 404 Not Found – Case or NGO does not exist.

* 500 Internal Server Error – Server/database failure.

# Get Case Donors

Endpoint: GET /cases/:id/donors  
Role: Authenticated Users  
Description: Retrieve all donors for a specific case.  

### Example Response (200 OK)  
{  
  "success": true,  
  "donor_count": 2,  
  "donors": [  
    {  
      "donor_name": "Alice Smith",  
      "amount": 500,  
      "status": "completed",  
      "created_at": "2025-12-02T09:00:00Z"  
    }  
  ]  
}

### Failure Notes

* 500 Internal Server Error – Server/database failure.

# Get Donation by ID

Endpoint: GET /donations/:id  
Role: Authenticated Users  
Description: Retrieve donation details for a specific donation.

### Example Response (200 OK)  
{  
  "success": true,  
  "donation": {  
    "id": 10,  
    "donor_name": "Alice Smith",  
    "ngo_name": "Health NGO",  
    "case_title": "Cancer Treatment",  
    "type": "money",  
    "amount": 500,  
    "status": "completed",  
    "created_at": "2025-12-02T09:00:00Z"  
  }  
}

### Failure Notes

* 404 Not Found – Donation does not exist.

* 500 Internal Server Error – Server/database failure.

# Get Donor Donations

Endpoint: GET /donations/donor/:id  
Role: Donor  
Description: Retrieve all donations made by a donor.  

### Example Response (200 OK)  
{  
  "success": true,  
  "count": 3,  
  "donations": [  
    {  
      "id": 10,  
      "case_title": "Cancer Treatment",  
      "type": "money",  
      "amount": 500,  
      "status": "completed",  
      "created_at": "2025-12-02T09:00:00Z"  
    }  
  ]  
}

### Failure Notes

* 500 Internal Server Error – Server/database failure.

# Get Patient Profile with Cases

Endpoint: GET /patients/:id/profile  
Role: Patient, Admin, or Doctor  
Description: Retrieve patient information along with their created cases.

### Example Response (200 OK)  
{  
  "success": true,  
  "patient": {  
    "full_name": "John Doe",  
    "email": "john@example.com",  
    "gender": "male",  
    "date_of_birth": "1990-01-01",  
    "medical_history": "No chronic illnesses"  
  },  
  "cases": [  
    {  
      "id": 1,  
      "title": "Cancer Treatment",  
      "status": "active",  
      "amount_raised": 1500  
    }  
  ]  
}

### Failure Notes

* 404 Not Found – Patient does not exist.

* 500 Internal Server Error – Server/database failure.

# Get Donation Receipt

Endpoint: GET /receipts/:donationId  
Role: Donor or Admin  
Description: Retrieve a receipt for a donation.

### Example Response (200 OK)  
{  
  "success": true,  
  "receipt": {  
    "donation_id": 10,  
    "donor_name": "Alice Smith",  
    "ngo_name": "Health NGO",  
    "case_title": "Cancer Treatment",  
    "type": "money",  
    "amount": 500,  
    "status": "completed",  
    "created_at": "2025-12-02T09:00:00Z",  
    "issued_at": "2025-12-06T17:00:00Z"  
  }  
}

### Failure Notes

* 404 Not Found – Donation/receipt not found.

* 500 Internal Server Error – Server/database failure.

# Dashboard Transactions

Endpoint: GET /dashboard/transactions  
Role: Admin, NGO, Donor, Patient  
Description: Retrieve all transactions visible to the user role (e.g., admin sees all, donor sees own donations).

### Example Response (200 OK)  
{  
  "success": true,  
  "count": 5,  
  "transactions": [  
    {  
      "donation_id": 10,  
      "donor_name": "Alice Smith",  
      "ngo_name": "Health NGO",  
      "case_title": "Cancer Treatment",  
      "type": "money",  
      "amount": 500,  
      "status": "completed",  
      "created_at": "2025-12-02T09:00:00Z"  
    }  
  ]  
}

### Failure Notes

* 403 Forbidden – Role not authorized to view transactions.

* 500 Internal Server Error – Server/database failure.