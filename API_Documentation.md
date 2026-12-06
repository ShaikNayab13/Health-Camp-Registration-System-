# Health Camp Registration System (HCRS) — REST API Documentation

**Institution:** Vasireddy Venkatadri International Technological University (VVITU)  
**Department:** Computer Science and Engineering (II B.Tech – I Sem)  
**Supervisor:** Mr. B. Avinash, M.Tech (Ph.D), Assistant Professor  
**Team Members:**  
- Syamala Venkata Mahesh Reddy (`2025DCSBT11007`)  
- Syed Nihaall (`2025DCSBT11008`)  
- Tupakula Syam (`2025DCSBT11040`)  
- Thati Trivikram (`2025DCSBT11020`)  
- Shaik Nayab (`2025DCSBT10989`)  

---

## REST API Endpoints

### 1. User Authentication (`FR1`, `FR2`)
- **Endpoint:** `POST /api/auth/login`
- **Access:** All Registered Roles
- **Request Body:**
```json
{
  "username": "staff_volunteer1",
  "password": "securepassword"
}
```
- **Response (`200 OK`):**
```json
{
  "status": "success",
  "user": {
    "id": 2,
    "username": "staff_volunteer1",
    "role": "Registration Staff"
  }
}
```

---

### 2. Create Health Camp (`FR3`)
- **Endpoint:** `POST /api/camps`
- **Access:** Administrator, Camp Coordinator
- **Request Body:**
```json
{
  "camp_name": "Community Health Camp",
  "camp_date": "2026-12-15",
  "venue": "Nambur, Guntur",
  "capacity": 250
}
```
- **Response (`201 Created`):**
```json
{
  "status": "success",
  "camp_id": 1,
  "message": "Camp created successfully."
}
```

---

### 3. Patient Registration & Token Generation (`FR4`, `FR5`, `FR6`)
- **Endpoint:** `POST /api/register`
- **Access:** Registration Staff / Volunteer, Patient
- **Request Body:**
```json
{
  "name": "Ravi Kumar",
  "age": 34,
  "phone": "9876543210",
  "camp_id": 1
}
```
- **Response (`201 Created`):**
```json
{
  "status": "success",
  "message": "Your registration is confirmed. Your token number is A-025.",
  "registration_id": "HCRS-2026-001",
  "token_number": "A-025"
}
```
- **Duplicate Warning (`409 Conflict`):**
```json
{
  "status": "warning",
  "message": "A possible existing patient record was found. Please verify the details before creating another registration.",
  "existing_token": "A-025"
}
```

---

### 4. View Camp Waiting Queue (`FR7`)
- **Endpoint:** `GET /api/queue/<camp_id>`
- **Access:** Registration Staff, Doctor / Medical Staff
- **Response (`200 OK`):**
```json
{
  "status": "success",
  "queue": [
    {
      "id": 1,
      "patient_name": "Ravi Kumar",
      "age": 34,
      "token_number": "A-001",
      "queue_status": "Completed"
    },
    {
      "id": 2,
      "patient_name": "Sita Devi",
      "age": 42,
      "token_number": "A-002",
      "queue_status": "Waiting"
    }
  ]
}
```

---

### 5. Record Vitals, Consultation & Referrals (`FR8`, `FR9`)
- **Endpoint:** `POST /api/consultation/<reg_id>`
- **Access:** Doctor / Medical Staff
- **Request Body:**
```json
{
  "blood_pressure": "120/80",
  "temperature": "98.6F",
  "pulse": "76 bpm",
  "notes": "General check-up normal. Advised routine hydration.",
  "referral": "None"
}
```
- **Response (`200 OK`):**
```json
{
  "status": "success",
  "message": "Vitals and consultation notes saved successfully."
}
```

---

### 6. Generate Camp Summary Report (`FR11`)
- **Endpoint:** `GET /api/reports/<camp_id>`
- **Access:** Administrator, Camp Coordinator
- **Response (`200 OK`):**
```json
{
  "camp_id": 1,
  "total_registrations": 120,
  "completed_consultations": 110,
  "waiting": 10,
  "referred_patients": 12
}
```

---
*This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes.*
