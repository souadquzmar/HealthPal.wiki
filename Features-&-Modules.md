# Remote Medical Consultations

## User Authentication & Doctor Verification
To enable remote consultations, HealthPal provides secure registration, login, and doctor verification functionality.

### User Registration
Endpoint: POST /auth/register  
Registers a new user (patient, doctor, counselor, or NGO). Doctors are initially unverified.

#### Example Request (Patient):
POST /auth/register  
{  
  "fullName": "John Doe",  
  "email": "john@example.com",  
  "password": "securePass123",  
  "role": "patient",  
  "gender": "male",  
  "date_of_birth": "1990-01-01",  
  "medical_history": "No chronic illnesses"  
}  

#### Example Response (201 Created):
{  
  "message": "User registered successfully",  
  "token": "<JWT Token>",  
  "user": {  
    "id": 1,  
    "full_name": "John Doe",  
    "role": "patient"  
  }  
}  

#### Notes:

* Doctors need admin verification before logging in.

* Passwords are hashed with bcrypt.

* JWT token valid for 7 days.

### User Login

Endpoint: POST /auth/login  
Authenticates users and returns a JWT token.

#### Example Request:

POST /auth/login  
{  
  "email": "john@example.com",  
  "password": "securePass123"  
}

#### Example Response (200 OK):

{  
  "message": "Login successfully",  
  "token": "<JWT Token>",  
  "user": {  
    "id": 1,  
    "full_name": "John Doe",  
    "role": "patient"  
  }  
}

#### Error Examples:

* Wrong password → 401 Unauthorized

* Doctor pending verification → 403 Forbidden

#### Notes:

* JWT token valid for 1 day.

* Only verified doctors can log in.

###  Doctor Verification (Admin Only)

Endpoint: PATCH /admin/verifyDoctor/:id  
Verifies a doctor account and adds them to the doctors table.

#### Example Request:

PATCH /admin/verifyDoctor/5  
{  
  "specialty": "Cardiology",  
  "license_number": "MD123456"  
}  

#### Example Response (200 OK):

{  
  "message": "Doctor verified and added to doctors table successfully."  
}  

#### Notes:

* Only admin users can perform this action.

* Transaction ensures database integrity.

#### Authentication Notes

* Protected routes require the Authorization: Bearer <JWT Token> header.

* Admin privileges are needed for doctor verification.

