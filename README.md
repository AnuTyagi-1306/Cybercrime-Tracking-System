<div align="center">

# Cybercrime Incident Tracking System

### Report. Investigate. Resolve.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)
[![HTML CSS JS](https://img.shields.io/badge/HTML%20CSS%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web)

</div>

---

## Overview

CITS is a full-stack cybercrime complaint management platform built with Flask and MySQL. It implements a three-tier role-based system — citizens file complaints, officers investigate cases, admins manage the entire pipeline — backed by stored procedures, audit logging, and auto-assignment logic.

Built as a DBMS course project demonstrating real-world system design: normalized schema, stored procedures, triggers, role-based access control, and a complete REST API.

---

## Screenshots

| Home | Citizen Registration | File Complaint |
|------|---------------------|----------------|
| ![Home](homescreen.png) | ![Register](citizen_registration.png) | ![Complaint](file_complaint.png) |

| Incident Details | Officer Portal | Case Management |
|-----------------|----------------|-----------------|
| ![Incident](complaint_section.png) | ![Officer](officer_portal.png) | ![Manage](manage_case.png) |

---

## Architecture

```mermaid
flowchart TD
  subgraph CLIENT["Frontend — HTML · CSS · JavaScript"]
    direction LR
    GUI["gui.html\nCitizen portal"]:::green
    ADM["admin.html\nAdmin panel"]:::green
  end

  subgraph API["REST API — Flask · Python"]
    direction LR
    AUTH["/api/register\n/api/login"]:::purple
    COMP["/api/file-complaint\n/api/complaints"]:::purple
    CASE["/api/complaint/:id\n/api/officer/*"]:::purple
    ADMR["/api/admin/*"]:::purple
  end

  subgraph DB["Database — MySQL"]
    direction LR
    subgraph TABLES["Core Tables"]
      T1["citizens · officers\ncomplaints · evidence"]:::teal
      T2["case_history\naudit_log"]:::teal
    end
    subgraph PROCS["Stored Procedures"]
      P1["register_citizen\nfile_complaint"]:::blue
      P2["get_citizen_complaints\nupdate_case_status"]:::blue
    end
    subgraph AUDIT["Triggers"]
      A1["trg_case_reassign\ntrg_status_change"]:::amber
    end
  end

  GUI -->|"JSON"| AUTH
  GUI -->|"JSON"| COMP
  GUI -->|"JSON"| CASE
  ADM -->|"JSON"| ADMR

  AUTH --> T1
  COMP --> P1
  CASE --> P2
  ADMR --> T1
  P1 --> A1
  P2 --> A1

  classDef green  fill:#14301a,stroke:#2d6a3f,color:#86efac
  classDef purple fill:#1e1535,stroke:#4a3d7a,color:#c4b5fd
  classDef teal   fill:#0a2828,stroke:#1a5a5a,color:#2dd4bf
  classDef blue   fill:#0e1e35,stroke:#1e4a7a,color:#60a5fa
  classDef amber  fill:#2a1e08,stroke:#6a4a10,color:#fbbf24
```

---

## Features

### Citizen Portal
- Register and login with email and password
- File cybercrime complaints with crime type, date, description, financial loss, urgency
- Auto-assignment to the least-loaded active officer on submission
- Track complaint status in real time — Pending, Under Investigation, Closed
- View full case details including assigned officer name, badge, department, and contact

### Officer Dashboard
- Secure officer login via email and password
- View all assigned cases with status and urgency
- Update case status and add investigation notes
- Full case history timeline per complaint

### Admin Panel
- View all citizens, officers, and complaints system-wide
- Add, deactivate, and remove officers
- Manually reassign cases between officers
- Take over cases directly (Admin Review status)
- Return admin-held cases back to auto-assignment
- Audit log of all system actions

### System-Level
- Stored procedures for registration and complaint filing with OUT parameter status codes
- Auto-assignment picks the officer with the fewest active cases
- `case_history` table tracks every status change and reassignment
- `audit_log` table driven by triggers for tamper-evident logging
- CORS-enabled API for frontend/backend separation

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, JavaScript (vanilla) |
| Backend | Python 3, Flask, flask-cors |
| Database | MySQL — stored procedures, triggers, normalized schema |
| API style | REST — JSON request/response |
| Auth | Role-based session check (Citizen / Officer / Admin) |

---

## Database Schema

```
citizens      — citizen_id, full_name, email, password, phone, address, city
officers      — officer_id, full_name, email, badge_number, department, rank, is_active, assigned_cases
complaints    — case_id, citizen_id, crime_type, description, urgency, financial_loss,
                status, assigned_officer_id, handled_by_admin, filed_date, last_updated
evidence      — evidence_id, case_id, file_name, file_type
case_history  — history_id, case_id, previous_officer, new_officer, changed_by, action_type, timestamp
audit_log     — log_id, action, action_timestamp
```

Stored procedures: `register_citizen`, `file_complaint`, `get_citizen_complaints`, `officer_login`, `get_officer_cases`, `update_case_status`

---

## Running Locally

### 1. Clone the repo

```bash
git clone https://github.com/AnuTyagi-1306/CITS.git
cd CITS
```

### 2. Install dependencies

```bash
pip install flask flask-cors mysql-connector-python python-dotenv
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your MySQL password:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=cits_db
```

### 4. Set up the database

```bash
mysql -u root -p < schema.sql
```

### 5. Run the backend

```bash
python app.py
# API running at http://localhost:5000
```

### 6. Open the frontend

Open `gui.html` in your browser for the citizen and officer portal, or `admin.html` for the admin panel.

---

## API Reference

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/api/register` | Citizen | Register new citizen |
| POST | `/api/login` | Citizen | Citizen login |
| POST | `/api/file-complaint` | Citizen | File a new complaint |
| GET | `/api/complaints/:citizen_id` | Citizen | Get all complaints |
| GET | `/api/complaint/:case_id` | Citizen/Officer | Get full case details |
| POST | `/api/officer-login` | Officer | Officer login |
| GET | `/api/officer/cases/:officer_id` | Officer | Get assigned cases |
| POST | `/api/officer/update-status` | Officer | Update case status |
| POST | `/api/admin/login` | Admin | Admin login |
| GET | `/api/admin/officers` | Admin | List all officers |
| POST | `/api/admin/add-officer` | Admin | Add new officer |
| DELETE | `/api/admin/remove-officer` | Admin | Remove an officer |
| GET | `/api/admin/cases` | Admin | View all complaints |
| POST | `/api/admin/handle-complaint` | Admin | Admin take over a case |
| POST | `/api/admin/return-to-officer` | Admin | Return case to officer |
| GET | `/api/admin/logs` | Admin | View audit log |

---

## Project Structure

```
CITS/
├── app.py               # Flask backend — all API routes
├── gui.html             # Citizen + officer frontend
├── admin.html           # Admin panel frontend
├── schema.sql           # MySQL schema, stored procedures, triggers, seed data
├── .env.example         # Environment variable template
├── .gitignore           # Excludes .env and cache files
└── *.png                # UI screenshots
```

---

## Roadmap

| Feature | Status |
|---------|--------|
| JWT-based authentication | Planned |
| File upload for evidence (images, PDFs) | Planned |
| Email/SMS notifications on status change | Planned |
| Live analytics dashboard | Planned |
| Cloud deployment (Render / Railway) | Planned |
| Password hashing with bcrypt | Planned |

---

## Security Note

This build uses plaintext passwords as it is a DBMS course project. Before any production use: hash passwords with `bcrypt`, store credentials in environment variables, add JWT authentication, and enable HTTPS.

---

<div align="center">

Built as a DBMS project · Flask + MySQL + Vanilla JS

[github.com/AnuTyagi-1306](https://github.com/AnuTyagi-1306)

</div>
