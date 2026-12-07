# SharePlate — Full-stack Food Waste Rescue Platform

This package contains the original SharePlate front-end prototype plus a Flask + MySQL REST API for accounts, donations, claims, notifications, admin summaries and CSV reports.

## Project structure

- `frontend/` — original HTML/CSS/JavaScript website, separated into files
- `backend/app.py` — Flask API routes
- `backend/config.py` — environment configuration
- `backend/db.py` — MySQL connection pool
- `backend/requirements.txt` — Python dependencies
- `backend/.env.example` — sample environment variables
- `database/shareplate.sql` — database and table creation script

## 1. Set up MySQL

1. Start MySQL Server.
2. Open MySQL Workbench or the MySQL command line.
3. Run the complete `database/shareplate.sql` script.

## 2. Set up Flask

Open a terminal in the `backend` folder and run:

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and enter your MySQL password and a strong `SECRET_KEY`.

Run the API:

```bash
python app.py
```

API health check: `http://127.0.0.1:5000/api/health`

## 3. Open the original website

Open `frontend/index.html` with VS Code Live Server. The original page remains a front-end demonstration and its existing sample cards/modal interactions are client-side. The new API is provided separately; the original UI has not yet been wired to every API route. Use an API client such as Postman to test the backend endpoints, or connect the frontend forms to the endpoints before presenting it as an integrated full-stack application.

## Main API endpoints

- `POST /api/register` — create donor, NGO or volunteer account
- `POST /api/login`, `POST /api/logout`, `GET /api/me` — session authentication
- `GET /api/donations` — browse and search available food
- `POST /api/donations` — donor creates a donation
- `POST /api/donations/<id>/claim` — NGO/volunteer claims food
- `GET /api/my/donations`, `GET /api/my/claims` — personal history
- `PATCH /api/claims/<id>/status` — volunteer updates pickup/delivery
- `GET /api/notifications` — notifications
- `GET /api/admin/summary`, `GET /api/admin/users` — admin dashboard data
- `GET /api/admin/report.csv` — download donation report

## Create an admin account

1. Register a normal account using `/api/register`.
2. In MySQL run:

```sql
UPDATE users SET role='admin' WHERE email='your-admin-email@example.com';
```

3. Log out and log in again so the session receives the admin role.

## Important implementation notes

- Passwords are stored as Werkzeug password hashes, not plain text.
- The backend uses session cookies. For production, serve over HTTPS, set a strong secret key, add CSRF protection, rate limiting, input validation, logging and backups.
- This project implements pickup status updates, not continuous GPS/live-map tracking. Live tracking requires a location provider, user consent and a secure mobile/browser location-sharing workflow.
- Notifications are stored in the database and returned by an API; real-time push/email/SMS delivery needs an additional provider.
- The original front-end prototype still uses sample data. The API is a backend starter and needs frontend API integration for a fully connected production system.
