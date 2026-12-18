# MEVI Management Portal

A simple **Student Management System (CRM)** built with **Python (Flask)**, **SQLite**, **HTML/CSS**, and **vanilla JavaScript**, packaged for deployment with **Docker** and **Gunicorn**.

## Features

- **Dashboard (`/`)** — Displays total students, total unique courses, and the 5 most recently added students.
- **Student Management (`/students`)** — Add students (`name`, `email`, `course`), live-filter the table with JavaScript, and delete records with a confirmation prompt.
- **JSON API (`/api/students`)** — Returns all student records as JSON.
- **Health Check (`/health`)** — Returns application health status (`{"application": "MEVI Management Portal", "status": "healthy"}`).
- **Persistent Storage** — Uses SQLite (`instance/management.db` by default, or a mounted Docker volume in production).

## Project Structure

```text
management_portal/
├── app.py                 # Flask app, routes, and SQLite database setup
├── requirements.txt       # Python dependencies (Flask, gunicorn)
├── Dockerfile             # Container image definition (Python 3.11 + Gunicorn)
├── .dockerignore          # Files excluded from Docker builds
├── .gitignore             # Files excluded from Git (venv, keys, local DBs)
├── templates/
│   ├── base.html          # Shared layout, navbar, alerts, and footer
│   ├── index.html         # Dashboard page
│   └── students.html      # Add student form & searchable student table
└── static/
    ├── style.css          # Page styling
    └── script.js          # Delete confirmation, live search, and alert close
```

## Run Locally (Python + Virtual Environment)

1. **Create and activate a virtual environment:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

2. **Install dependencies and start the app:**
   ```bash
   pip install -r requirements.txt
   python app.py
   ```

3. Open `http://localhost:5001` in your browser.

### Optional Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | `mevi-workshop-development-key` | Flask session/flash secret key |
| `DATABASE_PATH` | `instance/management.db` | Path to the SQLite database file |
| `PORT` | `5001` | Port used when running `python app.py` directly |

## Run with Docker (Gunicorn)

1. **Build the Docker image:**
   ```bash
   docker build -t mevi-management:v1 .
   ```

2. **Create a persistent Docker volume for SQLite:**
   ```bash
   docker volume create mevi-students-data
   ```

3. **Run the container:**
   - **Local testing (port `5000`):**
     ```bash
     docker run -d \
       --name mevi-management \
       -p 5000:5000 \
       -v mevi-students-data:/app/instance \
       -e SECRET_KEY="change-this-secret-key" \
       --restart unless-stopped \
       mevi-management:v1
     ```
   - **Server / AWS EC2 (port `80`):**
     ```bash
     docker run -d \
       --name mevi-management \
       -p 80:5000 \
       -v mevi-students-data:/app/instance \
       -e SECRET_KEY="$(openssl rand -hex 32)" \
       --restart unless-stopped \
       mevi-management:v1
     ```

## Routes Overview

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Dashboard with student/course counts and recent students |
| `GET` | `/students` | Full student list and Add Student form |
| `POST` | `/students/add` | Validate and add a new student |
| `POST` | `/students/<id>/delete` | Delete a student record by ID |
| `GET` | `/api/students` | Return all students as JSON |
| `GET` | `/health` | Health check endpoint |
