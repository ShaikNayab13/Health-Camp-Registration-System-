# Health Camp Registration System (HCRS)

An Activity-Based Learning (ABL) Software Engineering project developed to digitalize and streamline patient registration, token generation, queue management, vital entry, and reporting for community health camps.

---

## Team Details

* **Institution:** Vasireddy Venkatadri International Technological University (VVITU), Nambur, Guntur
* **Department:** Computer Science & Engineering (CSE) — II Year B.Tech, I Semester
* **Academic Year:** 2026–27
* **Supervisor:** Mr. B. Avinash, M.Tech (Ph.D), Assistant Professor

### Team Members
| Roll Number | Student Name |
| :--- | :--- |
| `2025DCSBT11007` | Syamala Venkata Mahesh Reddy |
| `2025DCSBT11008` | Syed Nihaall |
| `2025DCSBT11040` | Tupakula Syam |
| `2025DCSBT11020` | Thati Trivikram |
| `2025DCSBT10989` | Shaik Nayab |

---

## Project Overview

Traditional health camps rely on paper forms and manual spreadsheets, resulting in long registration queues, duplicate entries, misplaced records, and delayed reporting. The **Health Camp Registration System (HCRS)** provides a centralized, role-based web application to automate these workflows:

* **Role-Based Access Control:** Dedicated access for Administrators, Camp Coordinators, Registration Staff/Volunteers, Doctors/Medical Staff, and Patients.
* **Duplicate Prevention:** Automatically checks existing records before creating a new registration.
* **Automated Token & Queue Management:** Assigns unique tokens (e.g., `A-001`) and updates real-time consultation statuses (`Waiting`, `In Consultation`, `Completed`).
* **Clinical Vitals & Referrals:** Allows doctors to record temperature, pulse, blood pressure, consultation advice, and lab/hospital referrals.
* **Camp Reporting:** Generates camp-wise summary statistics and downloadable CSV reports.

---

## Technology Stack

* **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
* **Backend:** Python 3, Flask
* **Database:** MySQL 8
* **Testing & Version Control:** Postman, Selenium, Git, GitHub

---

## Repository Structure

```text
Health-Camp-Registration-System/
├── docs/
│   ├── Health_Camp_Registration_System_Report.pdf
│   └── API_Documentation.md
├── presentation/
│   └── Health_Camp_Registration_System.pptx
├── src/
│   ├── app.py
│   ├── auth_and_camps.py
│   ├── queue_and_reports.py
│   ├── index.html
│   ├── doctor_dashboard.html
│   └── schema.sql
└── README.md
```

---

## Setup & Installation Guide

### 1. Database Setup (MySQL 8)
1. Open your MySQL client and execute `src/schema.sql` to create the `hcrs_db` database and required tables (`users`, `camps`, `registrations`, `consultations`).
2. Update the database credentials (`user`, `password`, `host`) in `src/app.py`.

### 2. Backend Setup (Python & Flask)
1. Ensure **Python 3.8+** is installed.
2. Install required dependencies:
   ```bash
   pip install flask mysql-connector-python
   ```
3. Run the application:
   ```bash
   python src/app.py
   ```
4. Access the application in your browser at `http://127.0.0.1:5000`.

---

## Disclaimer
*This system is designed for administrative registration, queue coordination, and record keeping. Clinical diagnosis and treatment decisions remain strictly with qualified medical professionals.*
