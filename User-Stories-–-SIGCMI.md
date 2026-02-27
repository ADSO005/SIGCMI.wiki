# 📘 User Stories – SIGCMI

---

## 🟢 HU-01 – Patient Registration
**Related to:** RF-01

**As a** patient
**I want to** register in the system
**To** be able to schedule medical appointments

### 🎯 Acceptance Criteria
- The system must request name, email, password, and ID number.

- The email address must not be duplicated.

- The password must be stored encrypted.

- The user must be registered in the database.

---

## 🟢 HU-02 – Physician Registration
**Related to:** RF-02

**As an** administrator
**I want to** register physicians in the system
**So** they can manage their appointments

### 🎯 Acceptance Criteria
- Must include specialty.

- Must include available hours.

- The physician must have an assigned role.

- The information must be correctly stored in the database.

---

## 🟢 HU-03 – JWT Authentication
**Related to:** RF-03

**As a** user (patient, doctor, or administrator)
**I want to** log in securely
**To** access the system according to my role

### 🎯 Acceptance Criteria
- The system must validate credentials.

- It must generate a JWT token.

- The token must have an expiration time.

- It must redirect the user according to their role.
---

## 🟢 HU-04 – Medical Availability Management
**Related to:** RF-04

**As a** doctor
**I want to** define my availability
**So** patients can schedule appointments during available times

### 🎯 Acceptance Criteria
- The doctor can add times.

- There cannot be overlaps.

- Availability must be saved in the database.

---

## 🟢 HU-05 – Appointment Scheduling
**Related to:** RF-05

**As a** patient
**I want to** schedule a medical appointment
**To** receive care on an available date

### 🎯 Acceptance Criteria
- Only available times should be displayed.

- The appointment must be saved correctly.

- The doctor's availability must be updated.

---

## 🟢 HU-06 – Appointment Cancellation
**Related to:** RF-06

**As a** patient
**I want to** cancel an appointment
**To** release the reserved time slot

### 🎯 Acceptance Criteria
- The appointment status must change.

- The time slot must become available again.

- The doctor must be notified.

--

## 🟢 HU-07 – Appointment Rescheduling
**Related to:** RF-07

**As a** patient
**I want to** change the date of my appointment
**To** adjust it to my availability

### 🎯 Acceptance Criteria
- The previous appointment is released.

- A new available time slot is assigned.

- The database is updated successfully.
---

## 🟢 HU-08 – Automatic Notification
**Related to:** RF-08

**As a** user
**I want** to receive notifications about my appointment
**To** remember the scheduled date

### 🎯 Acceptance Criteria
- Send notification by email.

- Confirmation upon scheduling an appointment.

- Pre-appointment reminder.

- ---

## 🟢 HU-09 – Appointment History Inquiry
**Related to:** RF-09

**As a** patient
**I want** to consult my appointment history
**To** review my previous appointments

### 🎯 Acceptance Criteria
- Show past appointments.

- Show the status of each appointment.

- Sort them by date.

---

## 🟢 HU-10 – Administrative Dashboard
**Related to:** RF-10

**As** an administrator
**I want** to view general statistics
**To** manage the system

### 🎯 Acceptance Criteria
- Show number of registered users.

- Show active appointments.

- Show registered doctors.

- Allow basic user management.