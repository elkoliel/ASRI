<<<<<<< HEAD
# ASRI – Autonomous Attack Surface Intelligence & Risk Assessment Platform

## 1. Project Overview

ASRI is an Attack Surface Intelligence platform designed to discover and organize externally visible assets associated with a target domain.

The platform provides a web-based dashboard that allows users to initiate discovery scans, review discovered subdomains, inspect DNS resolution results, and manage scan history.

The current implementation combines a Python-based backend, a PostgreSQL database, and a web frontend.

## 2. Core Features

- **Subdomain Discovery:** Uses Subfinder to identify subdomains associated with a target domain.
- **DNS Resolution:** Resolves discovered hostnames into IP addresses.
- **Asset Management:** Stores and retrieves discovered assets from PostgreSQL.
- **Scan Management:** Creates scan records and tracks their execution status.
- **Dashboard:** Displays discovered asset statistics and resolved IP information.
- **Asset Search:** Filters discovered assets by domain.
- **CSV Export:** Exports asset records into CSV format.
- **Domain Validation:** Validates submitted domain names before starting discovery.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Data Validation | Pydantic |
| Database | PostgreSQL |
| Database Connectivity | Psycopg |
| Subdomain Discovery | Subfinder |
| DNS Resolution | Python Socket |
| Frontend | HTML, CSS, JavaScript |
| API Testing | PowerShell, FastAPI Swagger UI |

## 4. Project Structure

```text
ASRI/
│
├── backend/
│   ├── __init__.py
│   ├── main.py
│   └── database.py
│
├── discovery/
│   ├── main.py
│   ├── run_test.py
│   ├── test_dns.py
│   ├── validate_results.py
│   └── tools/
│       ├── subfinder.exe
│       ├── README.md
│       └── LICENSE.md
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── docs/
│   ├── SYSTEM_OVERVIEW.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_DOCUMENTATION.md
│   ├── DISCOVERY_ENGINE.md
│   └── TESTING_AND_VALIDATION.md
│
├── requirements.txt
└── README.md
```

## 5. System Requirements

- Windows, Linux, or macOS (subject to executable compatibility).
- Python 3.10 or later.
- PostgreSQL.
- Subfinder executable compatible with the operating system.
- A modern web browser.

## 6. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd ASRI
```

Replace the placeholder with the actual repository URL.

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure PostgreSQL

1. Install and start PostgreSQL.
2. Create a database named `asri_db`.
3. Configure the database connection using environment variables.
4. Ensure the required `scans` and `assets` tables exist.

**Security note:** Database credentials should be stored in environment variables and must never be committed to Git.

### Step 5: Start the Backend

From the project root:

```bash
uvicorn backend.main:app --reload
```

The backend should be available at:

```text
http://127.0.0.1:8000
```

### Step 6: Open the Frontend

Open `frontend/index.html` in a web browser.

Ensure the backend is running before using features that require API communication.

## 7. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend welcome message |
| GET | `/api/health` | Health check |
| GET | `/api/dashboard` | Dashboard statistics |
| GET | `/api/assets` | Retrieve discovered assets |
| GET | `/api/scans` | Retrieve scan history |
| POST | `/api/scans` | Create and execute a discovery scan |

Interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

## 8. Database Design

The current database contains two main tables:

- **scans:** Stores target domains, scan statuses, and execution timestamps.
- **assets:** Stores discovered domains, IP addresses, DNS resolution status, and associated scan IDs.

Each scan can be associated with multiple discovered assets.

## 9. Current Implementation Scope

The current version implements:

- Domain input validation.
- Subdomain enumeration.
- DNS resolution.
- Asset storage and retrieval.
- Scan history management.
- Dashboard statistics.
- Asset search and CSV export.

The following features are planned for future development and are not currently implemented:

- Port scanning.
- Service identification.
- Vulnerability assessment.
- Automated risk scoring.
- Priority findings generation.
- Automated report generation.
- Continuous monitoring.

## 10. Security Considerations

ASRI is intended for authorized attack surface discovery.

- Only scan domains that you own or have explicit permission to assess.
- Apply target authorization and scope restrictions before deployment.
- Store database credentials securely using environment variables.
- Restrict API access and configure CORS appropriately before production deployment.
- Review discovery results before using them for security decisions.

## 11. Documentation

Additional technical documentation is available in the `docs/` directory:

- `SYSTEM_OVERVIEW.md` – Project objectives and implementation scope.
- `ARCHITECTURE.md` – System architecture and discovery workflow.
- `DATABASE_DESIGN.md` – Database schema and relationships.
- `API_DOCUMENTATION.md` – API endpoints and request/response formats.
- `DISCOVERY_ENGINE.md` – Subdomain discovery and DNS resolution.
- `TESTING_AND_VALIDATION.md` – Testing activities and observed results.

## 12. Project Status

ASRI currently provides a working foundation for external attack surface discovery through subdomain enumeration and DNS resolution.

Additional security assessment and risk analysis capabilities are planned for future development.
=======
# Graduation_Project
Autonomous Attack Surface Intelligence &amp; Risk Assessment Platform
>>>>>>> e25ed6a84a268448aba1621d8c8f60f893299aa5
