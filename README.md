# VolunteerConnect – Live Shift Planner

A full-stack, multi-role Django & MySQL 8.0 volunteer coordination and live shift planning web application.

## Key Features

- **Role-Based Access Control (4 Roles)**:
  - **Volunteer**: Browse events/shifts, register with live conflict/capacity checks, withdraw from eligible shifts, view attendance history & announcements.
  - **Organizer**: Create/publish/close events, assign zones, create/edit/publish shifts, adjust shift capacity, monitor conflict alerts, publish announcements.
  - **Zone Lead**: Supervise assigned zones, view shift rosters, mark volunteer attendance (Present/Late/Absent/Excused), record check-in/out times, and flag staffing issues.
  - **Administrator**: Manage user accounts and roles, monitor system-wide dashboards, inspect immutable Audit Logs (accepted and rejected actions).
- **Live Shift Planner (`/shifts/live/`)**:
  - Real-time AJAX polling (`/shifts/api/live-data/`) with live server update timestamp, KPI counters, capacity progress bars, recent registrations feed, and schedule change alerts.
  - Explicit **Stale Data** and **Disconnected** status banners when polling stalls or fails.
- **Concurrency-Safe Conflict Prevention**:
  - Atomic database transactions (`transaction.atomic()`) with deterministic row-level locking (`select_for_update()` on `User` and `Shift`) and unique DB constraints (`unique_shift_volunteer_signup`).
  - Prevents duplicate registrations, overlapping shift time windows, excess-capacity assignments, unauthorized actions, and invalid capacity reductions below confirmed headcount.
- **Immutable Audit Trail (`/audit/`)**:
  - Tracks actor, role, action type, target record, timestamp, previous state, new state, outcome (`ACCEPTED` / `REJECTED`), and rejection reason.

## Technology Stack

- **Backend**: Python 3.13, Django 6.1, Django REST Framework, PyMySQL + Cryptography
- **Database**: MySQL 8.0 (primary; optional `DB_ENGINE=sqlite` for isolated local/CI testing)
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5, Bootstrap Icons, Chart.js

## Project Structure

- `volunteerconnect/` – Django settings, URL routing, WSGI/ASGI entrypoints
- `accounts/` – Custom `User`, `UserProfile`, auth views, RBAC decorators/permissions
- `events/` – `Event` and `Zone` models, event/zone management views
- `shifts/` – `Shift` and `Signup` models, concurrency-safe registration service, Live Shift Planner & polling API
- `attendance/` – `Attendance` model, Zone Lead roster, check-in/out & staffing issue reporting
- `notifications/` – `Announcement` model, topbar context processor, schedule change alerts
- `audit/` – `AuditLog` model, `record_audit` service, Admin audit viewer
- `core/` – Role-specific dashboards, Chart.js endpoints, `seed_data` management command
- `templates/` & `static/` – Responsive Bootstrap 5 UI with blue/white/dark-navy theme

## Setup & Installation

### 1. Create Virtual Environment & Install Dependencies
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure MySQL 8.0 & Environment Variables
Create the MySQL 8.0 database:
```sql
CREATE DATABASE volunteerconnect_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Copy `.env.example` to `.env` and update `DJANGO_SECRET_KEY` and `DB_PASSWORD`:
```powershell
Copy-Item .env.example .env
```

### 3. Apply Migrations & Load Seed Data
```powershell
python manage.py migrate
python manage.py seed_data
```

### 4. Run Automated Tests
```powershell
python manage.py test
```
*(To run tests against isolated SQLite without a local MySQL connection, set `$env:DB_ENGINE='sqlite'` before running `python manage.py test`.)*

### 5. Run the Development Server
```powershell
python manage.py runserver
```
Open `http://127.0.0.1:8000/` in your browser.

## Seeded Demo Accounts (After `manage.py seed_data`)

| Role | Username | Password |
| :--- | :--- | :--- |
| Administrator | `admin_demo` | `AdminPass!2026` |
| Organizer | `organizer_demo` | `OrganizerPass!2026` |
| Zone Lead (North) | `lead_north` | `ZoneLeadPass!2026` |
| Zone Lead (Medical) | `lead_med` | `ZoneLeadPass!2026` |
| Volunteer 1 | `vol_alex` | `VolunteerPass!2026` |
| Volunteer 2 | `vol_priya` | `VolunteerPass!2026` |
| Volunteer 3 | `vol_sam` | `VolunteerPass!2026` |

## Two-Browser Live Demonstration Checklist

1. Open **Browser A** (logged in as `vol_alex`) on `/shifts/live/` and **Browser B** (logged in as `organizer_demo` or `vol_sam`) on `/shifts/live/`.
2. Register `vol_sam` for an open shift in Browser B — Browser A automatically reflects the updated capacity and recent registration feed with a fresh server timestamp.
3. Attempt to register again for the same shift or an overlapping shift — the server rejects the request and logs a `REJECTED` entry in `/audit/`.
4. Attempt to register for the 1-seat full shift — rejected with capacity-full feedback.
5. Log in as `lead_north` on `/attendance/roster/` to mark attendance and report a staffing issue.
6. Log in as `organizer_demo` to edit shift capacity and observe the `SHIFT_CAPACITY_CHANGED` transition in `/audit/` (as `admin_demo`).
