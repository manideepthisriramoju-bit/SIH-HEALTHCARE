# 🏥 SIH Healthcare Medical Center Dashboard & Backend

A full-stack, clinical-grade medical center management platform built with **FastAPI**, **SQLite**, and the **Clinical Precision** Design System.

---

## 🚀 Features

- **📊 Clinical Analytics Dashboard**: Live metrics for total registered patients, today's appointments, pending diagnostic reports, and unread urgent alerts.
- **👥 Patient Directory**: Full CRUD operations for patient records, medical conditions, blood groups, known allergies, contact details, and complete consultation history.
- **📅 Appointment Scheduler**: Book, reschedule, confirm, complete, or cancel appointments with visit type filtering (Checkup, Follow-up, Consultation, Lab Results, Emergency).
- **🔬 Diagnostic Lab Reports**: Record laboratory and radiology test results with status classification (Normal, Abnormal, Pending Review) and physician notes.
- **🔔 Live Notifications & Alerts**: Real-time triage alerts (urgent review flags, new appointments, lab results ready) with unread badge tracking and mark-as-read actions.
- **🔍 Instant Universal Search**: Real-time cross-database search across patients, upcoming visits, and diagnostic files.
- **🩺 Physician Profile Settings**: Customizable doctor credentials, department info, clinic hours, and contact details.

---

## 🛠️ Tech Stack

- **Backend Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.14)
- **ASGI Server**: [Uvicorn](https://www.uvicorn.org/)
- **Database**: SQLite3 (Zero configuration, automatic schema creation & seed data)
- **Validation**: [Pydantic V2](https://docs.pydantic.dev/)
- **Frontend**: HTML5, Tailwind CSS, Google Inter typography, Material Symbols Outlined, Vanilla JS Async Fetch Controller.

---

## 📂 Project Structure

```
dashboard/
├── backend/
│   ├── __init__.py
│   ├── database.py         # SQLite connection, tables schema & realistic seed data
│   ├── models.py           # Pydantic schemas for request validation & responses
│   └── main.py             # FastAPI REST endpoints, CORS & static file mounting
├── static/
│   ├── index.html          # Interactive Clinical Precision Single Page Application
│   └── app.js              # Client controller, state management, modals & fetch logic
├── tests/
│   └── test_api.py         # Automated unit & integration tests
├── DESIGN.md               # Clinical Precision Design System guidelines
├── run_server.py           # One-command server runner
└── README.md               # Documentation & setup guide
```

---

## ⚡ Quick Start

### 1. Start the Server
Run the starter script:
```powershell
python run_server.py
```
Or with uvicorn directly:
```powershell
python -m uvicorn backend.main:app --reload --port 8000
```

### 2. Open the Web Application
Open your browser and navigate to:
👉 **[http://127.0.0.1:8000/](http://127.0.0.1:8000/)**

### 3. Interactive API Documentation
- **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 🧪 Running Automated Tests

Run the test suite:
```powershell
python -m unittest tests/test_api.py -v
```

---

## 📡 REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/stats` | Summary analytics for dashboard KPI cards |
| `GET` | `/api/patients` | List patients (supports `?search=...`) |
| `POST` | `/api/patients` | Register a new patient |
| `GET` | `/api/patients/{id}` | Get patient record with appointment & lab history |
| `PUT` | `/api/patients/{id}` | Update patient details |
| `DELETE` | `/api/patients/{id}` | Delete patient record |
| `GET` | `/api/appointments` | List appointments (supports `?status_filter=...&type_filter=...`) |
| `POST` | `/api/appointments` | Book a new appointment |
| `PATCH` | `/api/appointments/{id}/status` | Update appointment status (Confirmed, Pending, Completed, Cancelled) |
| `DELETE` | `/api/appointments/{id}` | Delete/cancel an appointment |
| `GET` | `/api/reports` | List diagnostic lab reports |
| `POST` | `/api/reports` | Create/upload a lab report |
| `DELETE` | `/api/reports/{id}` | Delete a diagnostic report |
| `GET` | `/api/notifications` | List clinic alerts and notifications |
| `PATCH` | `/api/notifications/{id}/read` | Mark a notification as read |
| `POST` | `/api/notifications/mark-all-read` | Mark all notifications as read |
| `GET` | `/api/doctor` | Get physician profile and clinic hours |
| `PUT` | `/api/doctor` | Update physician profile |
| `GET` | `/api/search?q={query}` | Global search across patients, visits, and reports |
