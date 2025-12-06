The HealthPal database is designed to manage patients, doctors, consultations, medical cases, donations, NGOs, counseling, and related health services. It is implemented in MySQL and follows a relational schema with clear relationships and constraints.

# Database: healthpal
## users

Stores all system users, including patients, doctors, donors, NGOs, admins, and counselors.

### Key Fields: 
id, full_name, email, password_hash, role, created_at

### Notes:

* role determines access and privileges.

* email is unique.

* Related to patients, doctors, counselors, ngos.

## patients

Stores additional information for users with role patient.

### Key Fields: 
id, user_id, gender, date_of_birth, medical_history

### Relationships: 
user_id → users.id

### Notes: 
Patient records are deleted automatically if the corresponding user is deleted.

## doctors

Stores doctor-specific information.

### Key Fields: 
id, user_id, specialty, license_number

### Relationships: 
user_id → users.id

### Notes: 
Doctors must be verified before being assigned consultations.

## appointments

Stores scheduled consultations between patients and doctors.

### Key Fields: 
id, patient_id, doctor_id, scheduled_at, status, notes

### Relationships:

* patient_id → patients.id

* doctor_id → doctors.id

### Notes:

* Status can be pending, confirmed, completed, cancelled.

* Messages and calls related to an appointment are stored in separate tables.

## ngos

Stores NGO information.

### Key Fields: 
id, user_id, organization_name, description

### Relationships: 
user_id → users.id

## cases

Stores medical cases created by patients for donations.

### Key Fields: 
id, patient_id, title, description, category, location, goal_amount, amount_raised, status

### Relationships: 
patient_id → patients.id

### Notes: 
Status can be active, resolved, in_progress.

## donations

Stores donations made by donors to cases or NGOs.

### Key Fields: 
id, donor_id, ngo_id, case_id, type, amount, status, created_at

### Relationships:

* donor_id → users.id

* ngo_id → ngos.id

* case_id → cases.id

### Notes: 
Type can be medicine, money, or supplies. Status: pending, received, cancelled.

## counselors

Stores counselor information.

### Key Fields: 
id, user_id, specialty, description, available

### Relationships: 
user_id → users.id

## counseling_sessions

Stores scheduled sessions between counselors and patients.

### Key Fields: 
id, counselor_id, patient_id, scheduled_at, status, notes

### Relationships:

* counselor_id → counselors.id

* patient_id → patients.id

### Notes: 
Status can be pending, confirmed, completed, cancelled.

## therapy_sessions & therapy_messages

Stores live/active therapy sessions and messages.

### therapy_sessions Key Fields: 
id, counselor_id, patient_id, started_at, status

### therapy_messages Key Fields: 
id, session_id, sender_role, message, sent_at

### Relationships:

* therapy_messages.session_id → therapy_sessions.id

* therapy_sessions.counselor_id → counselors.id

* therapy_sessions.patient_id → patients.id

## consultation_messages & consultation_calls

Stores messages and active calls for doctor-patient consultations.

### Key Fields (messages): 
id, consultation_id, sender_role, message, sent_at

### Key Fields (calls): 
id, consultation_id, started_by, started_at, ended_at, status

### Relationships:

* consultation_messages.consultation_id → appointments.id

* consultation_calls.consultation_id → appointments.id

### Notes: 
Supports real-time consultation communication and call tracking.

## support_groups & group_posts

Manages support groups for mental health discussion.

### support_groups Key Fields: 
id, name, description, created_by, moderator_id

### group_posts Key Fields: 
id, group_id, user_id, content, removed

### Relationships:

* group_posts.group_id → support_groups.id

* group_posts.user_id → users.id

## ngos_partners, medical_missions, mission_schedules, mission_notifications

Manages NGO partners and field medical missions.

### ngo_partners Key Fields: 
id, user_id, organization_name, verified

### medical_missions Key Fields: 
id, ngo_id, title, start_date, end_date, type, status

### mission_schedules Key Fields: 
id, mission_id, doctor_id, patient_id, scheduled_at, status

### mission_notifications Key Fields: 
id, mission_id, community_id, message

### Relationships:

* Missions are linked to NGO partners.

* Schedules link doctors and patients to missions.

* Notifications inform communities of mission updates.

## medicines, equipment, inventory

Manages medical supplies and equipment.

### medicines Key Fields: 
id, name, quantity, status

### equipment Key Fields: 
id, name, available, location

### inventory Key Fields: 
id, item_name, category, quantity, status

## health_guides, health_alerts, workshops

Manages educational and public health resources.

### health_guides Key Fields: 
id, title, category, content, language

### health_alerts Key Fields: 
id, title, description, severity, is_active, closed_at

### workshops Key Fields: 
id, title, description, date, location, type, link

### Relationships Overview

* users → patients, doctors, counselors, ngos

* patients → appointments, cases, counseling_sessions, therapy_sessions

* doctors → appointments, mission_schedules

* cases → donations

* appointments → consultation_messages, consultation_calls

* counselors → counseling_sessions, therapy_sessions

* ngos → donations, medical_missions

### Notes:

* Foreign key constraints ensure referential integrity.

* Deleting a user cascades to patient/doctor/counselor records.

* Enum types enforce allowed values for status, roles, and categories.

* Timestamp fields track creation and update times for auditing.