# fastapi-modular

A production-ready **FastAPI** project built with a modular structure — routers, models, middleware, dependencies (auth & logging) all separated into their own modules.

This project is the companion code for the Medium series:
- **Part 1:** [Building a Production-Ready FastAPI Project with Modular Structure](https://medium.com/@shivampahariya6225/building-a-production-ready-fastapi-project-with-modular-structure-c21becfd3595?postPublishedType=initial)
- **Part 2:** Extending FastAPI with Dependencies — JWT Authentication & Authorization *(link coming soon)*

---

## Project Structure

```
fastapi-modular/
├── src/
│   ├── __init__.py
│   ├── main.py                        # App entry point
│   ├── routers/
│   │   ├── __init__.py
│   │   └── user_data_router.py        # User data endpoints
│   ├── models/
│   │   ├── __init__.py
│   │   └── user_data_models.py        # Pydantic request/response models
│   ├── services/
│   │   └── __init__.py                # Business logic layer
│   ├── middleware/
│   │   ├── __init__.py
│   │   └── cors.py                    # CORS middleware
│   └── dependencies/
│       ├── __init__.py
│       ├── auth.py                    # HTTPBearer, JWT validation & authorization
│       └── logger.py                  # Singleton logger
├── logs/                              # Auto-created on first run
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Prerequisites

- Python 3.7+

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shivam6225/fastapi-modular.git
cd fastapi-modular
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the server

```bash
uvicorn src.main:app --reload
```

Or run directly with Python:

```bash
python src/main.py
```

The server starts at **http://localhost:8000**

---

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/health` | None | Health check — verify the service is running |
| `POST` | `/user-data/get-user-data` | Bearer JWT | Fetch user data by `user_id` |

### Interactive Docs

FastAPI auto-generates a Swagger UI — no setup needed:

```
http://localhost:8000/docs
```

Click the **Authorize** button in Swagger UI and paste your JWT token to test protected endpoints.

---

## Authentication & Authorization

Protected routes use FastAPI's `Depends()` system with [`src/dependencies/auth.py`](src/dependencies/auth.py) to separate security concerns from route handlers:

- **Security Scheme:** `HTTPBearer` extracts the Bearer token from the `Authorization` header.
- **Authentication (AuthN):** `authenticate_user` decodes and verifies the JWT using `python-jose` (`HS256`), checks expiration and signature, and ensures a `name` claim is present.
- **Authorization (AuthZ):** Checks the decoded `name` against the demo allowlist (`authorized_users`: `"Shivam Pahariya"`, `"Sample1"`, `"Sample2"`).

### Generating a Test Token

You can generate a valid token using [jwt.io](https://www.jwt.io/) with:

- **Algorithm:** `HS256`
- **Payload:**
  ```json
  {
    "name": "Shivam Pahariya"
  }
  ```
- **Secret:** `samplesecretkey_fordemo_usingthiskeyforAuth`

Pass the generated token in the request header:

```http
Authorization: Bearer <your-jwt-token>
```

> **Note:** The hardcoded secret key and in-memory `authorized_users` list are for demonstration only. In production, store signing keys in environment variables/secret managers and manage roles/permissions via a database or identity provider (e.g., Azure AD/Entra ID, Okta).

---

## Example Request

**POST** `/user-data/get-user-data`

```http
Authorization: Bearer <your-jwt-token>
Content-Type: application/json
```

```json
{
  "user_id": 1
}
```

**Response `200 OK`**

```json
{
  "user_id": 1,
  "name": "Shivam Pahariya",
  "email": "shivam.pahariya@example.com",
  "age": 25,
  "address": "Karnataka, India"
}
```

**Response `401 Unauthorized`** (expired token, invalid token, or missing `name` claim)

```json
{
  "detail": "Invalid token"
}
```

**Response `403 Forbidden`** (valid token, but user not in `authorized_users`)

```json
{
  "detail": "User not authorized to access this resource"
}
```

**Response `404 Not Found`** (when `user_id <= 0`)

```json
{
  "detail": "User Not Found or Invalid User ID"
}
```

---

## Logging

Logs are written automatically to the `logs/` folder on startup/first request (including the authenticated requester's username for protected routes):

```
logs/
└── user_data_logs/
    └── user_data_router_YYYY-MM-DD_HH-MM-SS.log
```

---

## Author

**Shivam Pahariya**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/shivam-pahariya-3963aa183/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/shivam6225)

