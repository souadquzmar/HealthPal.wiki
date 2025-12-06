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