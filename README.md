# Job Board Platform – Django + MongoDB Backend

A beginner-friendly REST API backend for employers and candidates. Django REST Framework handles HTTP APIs; **PyMongo stores all application data in MongoDB**.

> Important: Django's built-in ORM does not officially support MongoDB. This project deliberately uses PyMongo rather than an unofficial Django ORM adapter. User accounts, employers, candidates, jobs, resumes, applications and notifications are stored in MongoDB collections.

## Features
- Candidate and employer registration/login with hashed passwords and JWT authentication
- Job creation, listing, searching, filtering, updating and soft deletion
- Resume upload (PDF/DOC/DOCX, maximum 5 MB)
- Candidate job applications and duplicate-application protection
- Employer application list and status updates
- In-app notifications for new applications and status changes
- Admin statistics endpoint

## Requirements
- Python 3.10+
- MongoDB Community Server running locally, or a MongoDB Atlas connection string
- Windows 10/11, macOS or Linux

## Windows setup
Open PowerShell in the extracted project folder:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once in the same terminal:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

Install dependencies:
```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create your environment file:
```powershell
Copy-Item .env.example .env
```
Edit `.env` and set strong, private values for `SECRET_KEY` and `JWT_SECRET`. For MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string.

Start MongoDB, then run:
```powershell
python manage.py runserver
```

API base URL: `http://127.0.0.1:8000/api/`

Check connection:
`GET http://127.0.0.1:8000/api/health/`

The first health request creates the required MongoDB indexes.

## Authentication
Register or login. Copy the returned `token`, then send it on protected routes:

`Authorization: Bearer YOUR_TOKEN`

Registration JSON:
```json
{
  "name": "Sai Candidate",
  "email": "candidate@example.com",
  "password": "StrongPass123!",
  "role": "candidate"
}
```
For an employer, set `"role": "employer"`.

### Create an admin account
For safety, public registration cannot create admins. In a Python shell from the project folder:
```powershell
python manage.py shell
```
Then:
```python
from django.contrib.auth.hashers import make_password
from jobs.mongo import get_db
from jobs.utils import now_utc
db = get_db()
db.users.insert_one({
    "name": "Platform Admin",
    "email": "admin@example.com",
    "password": make_password("ChangeThisAdminPass123!"),
    "role": "admin",
    "is_active": True,
    "created_at": now_utc()
})
```
Exit the shell. Log in through `/api/auth/login/` to receive an admin token. Change the sample password immediately.

## API reference

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/api/health/` | Public | MongoDB connection check |
| POST | `/api/auth/register/` | Public | Register candidate/employer |
| POST | `/api/auth/login/` | Public | Login and receive JWT |
| GET | `/api/jobs/` | Public | Browse/search/filter jobs |
| POST | `/api/jobs/` | Employer | Create a job |
| GET | `/api/jobs/{job_id}/` | Public | Job details |
| PATCH | `/api/jobs/{job_id}/` | Owner employer | Edit job |
| DELETE | `/api/jobs/{job_id}/` | Owner employer | Close job |
| POST | `/api/resumes/` | Candidate | Upload resume |
| GET | `/api/resumes/` | Candidate | List own resumes |
| POST | `/api/applications/` | Candidate | Apply for a job |
| GET | `/api/applications/my/` | Candidate | Track own applications |
| GET | `/api/employer/applications/` | Employer | View applications to own jobs |
| PATCH | `/api/applications/{application_id}/status/` | Employer | Update application status |
| GET | `/api/notifications/` | Logged-in user | List notifications |
| PATCH | `/api/notifications/{id}/read/` | Owner | Mark notification read |
| GET | `/api/admin/stats/` | Admin | Platform statistics |

### Job search filters
Example:
`GET /api/jobs/?q=python&location=Hyderabad&job_type=Full-time&min_salary=30000&page=1&limit=10`

Supported query parameters: `q`, `location`, `job_type`, `company`, `min_salary`, `page`, `limit`.

### Create a job
```json
{
  "title": "Junior Python Developer",
  "description": "Build and maintain Python applications.",
  "company": "Example Technologies",
  "location": "Hyderabad",
  "job_type": "Full-time",
  "salary_min": 25000,
  "salary_max": 40000,
  "skills": ["Python", "Django", "MongoDB"],
  "experience": "Fresher"
}
```

### Upload a resume
Use multipart/form-data with field name `resume`. Accepted formats: PDF, DOC, DOCX. Maximum size: 5 MB.

### Apply for a job
```json
{
  "job_id": "MONGODB_JOB_OBJECT_ID",
  "resume_id": "OPTIONAL_RESUME_OBJECT_ID"
}
```

### Update application status
Allowed values: `submitted`, `reviewing`, `shortlisted`, `rejected`, `hired`.
```json
{
  "status": "shortlisted",
  "note": "Selected for the first interview."
}
```

## MongoDB collections
- `users` – login identity, password hash, role
- `employers` – employer/company profile
- `candidates` – candidate profile
- `jobs` – job listings
- `resumes` – resume metadata and local file path
- `applications` – job application and status history fields
- `notifications` – in-app alerts

## Kaggle job dataset (optional)
The backend can serve imported job records from the `jobs` collection. Download a job-postings CSV from Kaggle and import it only after checking its dataset licence and column names. This starter does not automatically download Kaggle data or assume a specific CSV schema. For real imported postings, map fields such as title, description, company, location, job type, salary and skills into the job document structure.

## Production notes
Before deployment: set `DEBUG=False`, use strong secrets, restrict `ALLOWED_HOSTS` and CORS, serve uploads from private object storage, enforce HTTPS, add rate limiting/email delivery, virus-scan uploaded resumes, and use a managed MongoDB service with backups. In-app notifications are stored in MongoDB; email notifications require an email provider integration.
