# DepreSense — Backend Architecture

> **Version:** 1.0.0  
> **Framework:** FastAPI (Python 3.11)  
> **Last Updated:** March 2026

---

## Table of Contents

1. [Overview](#overview)
2. [Directory Structure](#directory-structure)
3. [Application Entry Point](#application-entry-point)
4. [Configuration](#configuration)
5. [Middleware Stack](#middleware-stack)
6. [Route Modules](#route-modules)
7. [Service Layer](#service-layer)
8. [Data Models (Schemas)](#data-models-schemas)
9. [Utility Layer](#utility-layer)
10. [Authentication Architecture](#authentication-architecture)
11. [EEG Processing Pipeline](#eeg-processing-pipeline)
12. [Database Design](#database-design)
13. [Error Handling](#error-handling)
14. [Logging & Observability](#logging--observability)
15. [Deployment Architecture](#deployment-architecture)

---

## Overview

The DepreSense backend is a **FastAPI** application that provides a REST API for an AI-powered EEG-based depression detection system. It handles:

- **Clinician authentication** — email/password with OTP-based two-factor authentication
- **Admin panel** — hardcoded admin login with OTP, user management, system logs, settings
- **EEG file management** — .edf file upload, validation, storage, and metadata
- **Depression prediction** — CNN-Souping model inference with SHAP explainability
- **System health monitoring** — API, database, and model status endpoints

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React + Vite)                  │
│              http://localhost:8080  (Production: Firebase)    │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP/JSON
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                 Middleware Pipeline                          │
│   CORS → Logging → Auth → Error Handler                     │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  FastAPI Route Layer                         │
│  /auth/*  │  /eeg/*  │  /predictions/*  │  /admin/*  │ /health/* │
└──────┬────────┬──────────┬──────────────┬────────────┬──────┘
       │        │          │              │            │
       ▼        ▼          ▼              ▼            ▼
┌──────────────────────────────────────────────────────────────┐
│                    Service Layer                              │
│  OTP Service │ Firestore Service │ EEG Processor │ Model     │
│  SHAP Explainer │ Model Inference                            │
└──────────────────────────┬───────────────────────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Firebase │ │ Firebase │ │  Local   │
        │   Auth   │ │ Firestore│ │   Disk   │
        │          │ │    DB    │ │ (uploads)│
        └──────────┘ └──────────┘ └──────────┘
```

---

## Directory Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app instance & startup/shutdown
│   ├── config.py                # Configuration (env vars / .env)
│   │
│   ├── middleware/
│   │   ├── auth_middleware.py    # Firebase ID-token verification
│   │   ├── error_handler.py     # Global exception handlers
│   │   └── logging_middleware.py # Request/response logging + X-Request-ID
│   │
│   ├── routes/
│   │   ├── auth.py              # Signup, login, OTP, forgot/change password
│   │   ├── eeg.py               # EEG file upload, list, info, delete
│   │   ├── predictions.py       # Model inference, SHAP, prediction history
│   │   ├── admin.py             # Admin login, user mgmt, logs, settings
│   │   └── health.py            # Health checks + system status
│   │
│   ├── schemas/
│   │   ├── user.py              # Auth request/response Pydantic models
│   │   ├── eeg.py               # EEG file Pydantic models
│   │   ├── prediction.py        # Prediction Pydantic models
│   │   └── admin.py             # Admin panel Pydantic models
│   │
│   ├── services/
│   │   ├── firestore_service.py # Firestore CRUD (users, EEG, predictions)
│   │   ├── otp_service.py       # OTP generation, storage, verification, email
│   │   ├── eeg_processor.py     # EDF file validation
│   │   ├── model_inference.py   # CNN-Souping model inference
│   │   └── shap_explainer.py    # SHAP feature importance computation
│   │
│   ├── models/
│   │   └── model_loader.py      # ML model loading/unloading + SHAP background
│   │
│   └── utils/
│       ├── firebase_client.py   # Firebase Admin SDK initialization
│       ├── file_handler.py      # File upload/delete/validation utilities
│       ├── id_generator.py      # Unique ID generation
│       ├── logger.py            # Structured logging setup
│       └── request_context.py   # Per-request context (request ID, timing)
│
├── config/
│   └── firebase-service-account.json  # Firebase credentials (gitignored)
│
├── uploads/                     # Temporary .edf file storage
├── .env                         # Environment variables
└── requirements.txt             # Python dependencies
```

---

## Application Entry Point

**File:** `app/main.py`

The FastAPI application is created and configured in this file:

```python
app = FastAPI(
    title="DepreSense API",
    version="1.0.0",
    description="EEG-based depression detection system",
)
```

### Startup Sequence

1. **Structured logging** is initialized via `setup_logging()`
2. **Middleware** is registered (Logging → CORS)
3. **Error handlers** are registered globally
4. **Routers** are mounted: `health`, `auth`, `eeg`, `predictions`, `admin`
5. **ML model** is loaded into memory (CNN-Souping + SHAP background data)

### Shutdown Sequence

1. ML model is unloaded from memory to free resources

### Root Endpoint

```
GET /  →  { "status": "ok" }
```

---

## Configuration

**File:** `app/config.py`

Configuration is managed via **Pydantic Settings**, reading from a `.env` file:

| Variable | Default | Description |
|----------|---------|-------------|
| `FIREBASE_CREDENTIALS_PATH` | `config/firebase-service-account.json` | Firebase service account key |
| `FIREBASE_API_KEY` | *(empty)* | Firebase Web API key for REST auth |
| `MODEL_PATH` | `../output/model` | Path to trained CNN-Souping model |
| `SHAP_BG_PATH` | `../output/assets/shap_bg_ec.npy` | SHAP background data |
| `ALLOWED_ORIGINS` | `http://localhost:5173,...` | CORS allowed origins (comma-separated) |
| `DEBUG` | `True` | Enables hot-reload and verbose logging |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `8000` | Server bind port |
| `LOG_LEVEL` | `INFO` | Python logging level |
| `MAX_FILE_SIZE_MB` | `50` | Maximum EEG file upload size |
| `UPLOAD_DIR` | `uploads` | Directory for uploaded .edf files |
| `SMTP_EMAIL` | *(empty)* | Gmail sender address for OTP emails |
| `SMTP_PASSWORD` | *(empty)* | Gmail app-specific password |
| `SMTP_SERVER` | `smtp.gmail.com` | SMTP server |
| `SMTP_PORT` | `465` | SMTP SSL port |
| `OTP_EXPIRY_MINUTES` | `5` | OTP code lifetime |
| `OTP_MAX_ATTEMPTS` | `3` | Wrong-code lockout threshold |

---

## Middleware Stack

Middleware is applied in order (outermost first):

### 1. Logging Middleware (`logging_middleware.py`)

- Assigns a unique **X-Request-ID** (UUID) to every request
- Creates a `RequestContext` stored via Python `contextvars`
- Logs incoming request (method, path) and outgoing response (status, timing)
- Attaches the request ID as a response header

### 2. CORS Middleware

- Configured via `ALLOWED_ORIGINS` environment variable
- Allows all methods and headers
- Credentials are enabled for cookie-based flows

### 3. Auth Middleware (`auth_middleware.py`)

Applied per-route as a **FastAPI dependency** (`Depends(get_current_user)`):

- Extracts `Bearer <token>` from the `Authorization` header
- Verifies the Firebase ID token via the Admin SDK
- Returns decoded user info: `{ uid, email, name }`
- Handles: `MISSING_TOKEN`, `TOKEN_EXPIRED`, `TOKEN_REVOKED`, `INVALID_TOKEN`

### 4. Error Handler (`error_handler.py`)

Registers global exception handlers for a consistent error JSON shape:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "status_code": 400,
    "timestamp": "2026-03-13T10:30:00Z"
  }
}
```

**Custom Exception Classes:**

| Exception | Code | Status |
|-----------|------|--------|
| `InvalidFileFormatError` | `INVALID_FILE_FORMAT` | 400 |
| `FileTooLargeError` | `FILE_TOO_LARGE` | 413 |
| `FileNotFoundAppError` | `FILE_NOT_FOUND` | 404 |
| `UnauthorizedError` | `UNAUTHORIZED` | 401 |
| `ForbiddenError` | `FORBIDDEN` | 403 |
| `ModelNotLoadedError` | `MODEL_NOT_LOADED` | 503 |
| `InferenceError` | `INFERENCE_ERROR` | 500 |
| `PreprocessingError` | `PREPROCESSING_ERROR` | 500 |
| `FirestoreError` | `FIRESTORE_ERROR` | 500 |

---

## Route Modules

### Auth Routes (`/auth`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auth/signup` | ✗ | Create account + send OTP |
| POST | `/auth/verify-otp` | ✗ | Verify email OTP after signup |
| POST | `/auth/resend-otp` | ✗ | Resend OTP to email |
| POST | `/auth/login` | ✗ | Direct login (returns token) |
| POST | `/auth/login-send-otp` | ✗ | 2FA step 1: verify creds + send OTP |
| POST | `/auth/login-verify-otp` | ✗ | 2FA step 2: verify OTP + return token |
| GET | `/auth/me` | ✓ | Get current user profile |
| POST | `/auth/logout` | ✓ | Revoke refresh tokens |
| POST | `/auth/forgot-password` | ✗ | Step 1: send OTP for reset |
| POST | `/auth/forgot-password/verify-otp` | ✗ | Step 2: verify OTP, get reset_token |
| POST | `/auth/forgot-password/reset` | ✗ | Step 3: set new password |
| POST | `/auth/change-password` | ✓ | Change password (authenticated) |

### EEG Routes (`/eeg`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/eeg/upload` | ✓ | Upload .edf file |
| GET | `/eeg/files` | ✓ | List all uploaded files |
| GET | `/eeg/files/{file_id}` | ✓ | Get specific file metadata |
| DELETE | `/eeg/files/{file_id}` | ✓ | Delete file from disk + Firestore |

### Prediction Routes (`/predictions`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/predictions/predict` | ✓ | Run MDD prediction + SHAP |
| GET | `/predictions/history` | ✓ | Get all past predictions |
| GET | `/predictions/{prediction_id}` | ✓ | Get specific prediction |

### Admin Routes (`/admin`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/admin/login` | ✗ | Admin login → send OTP |
| POST | `/admin/verify-otp` | ✗ | Verify OTP → return admin token |
| GET | `/admin/users` | Admin | List users (filter by status) |
| POST | `/admin/users` | Admin | Add new user |
| PUT | `/admin/users/{user_id}` | Admin | Edit user details |
| DELETE | `/admin/users/{user_id}` | Admin | Soft-delete user (→Removed) |
| POST | `/admin/users/{user_id}/restore` | Admin | Restore removed user |
| GET | `/admin/logs` | Admin | Get system logs + statistics |
| POST | `/admin/logs` | Admin | Create manual log entry |
| GET | `/admin/settings` | Admin | Get admin settings |
| PUT | `/admin/settings` | Admin | Update admin settings |
| GET | `/admin/maintenance-status` | ✗ | Check if maintenance mode is on |

### Health Routes (`/health`)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/health` | ✗ | API health + uptime |
| GET | `/health/model` | ✗ | ML model status + version |
| GET | `/health/firebase` | ✗ | Firebase connection status |
| GET | `/health/system-status` | ✓ | Combined status + clinician metrics |

---

## Service Layer

### OTP Service (`otp_service.py`)

Handles one-time password operations for all OTP flows:

- **`generate_otp()`** — generates a cryptographically secure 6-digit code
- **`store_otp(email, otp, expiry_minutes)`** — persists to Firestore `otp_codes` collection with TTL
- **`verify_otp(email, otp)`** — validates code, checks expiry, enforces max attempts
- **`delete_otp(email)`** — removes OTP document after successful verification
- **`send_otp_email(email, otp)`** — sends OTP via Gmail SMTP (SSL on port 465)

### Firestore Service (`firestore_service.py`)

Centralized database access layer with performance logging:

| Domain | Collections | Operations |
|--------|------------|------------|
| **Users** | `users/{uid}` | create, get, update |
| **EEG Files** | `users/{uid}/eeg_files/{file_id}` | save, get, list, update status, delete |
| **Predictions** | `users/{uid}/predictions/{pred_id}` | save, get, list, delete |

### EEG Processor (`eeg_processor.py`)

- **`validate_edf_file(path)`** — verifies the uploaded file is a valid EDF recording using the MNE library

### Model Inference (`model_inference.py`)

- **`run_inference(processed_data)`** — runs the CNN-Souping model on preprocessed EEG spectrograms
- **`format_prediction(raw)`** — converts raw output to structured result with probability, risk level, confidence

### SHAP Explainer (`shap_explainer.py`)

- **`generate_shap_explanation(data, prediction)`** — computes per-channel SHAP values
- **`format_explanation(raw)`** — produces top features list and human-readable summary

### Model Loader (`model_loader.py`)

- **`get_model()`** — loads and caches the trained model from disk
- **`get_shap_background()`** — loads SHAP background data from `.npy` file
- **`is_model_loaded()`** — boolean check for health endpoints
- **`unload_model()`** — frees model from memory on shutdown

---

## Data Models (Schemas)

### User Schemas (`schemas/user.py`)

```
SignupRequest         → { email, password, name }
LoginRequest          → { email, password }
LoginOTPVerifyRequest → { email, password, otp }
OTPVerificationRequest → { email, otp }
ResendOTPRequest      → { email }
ForgotPasswordRequest → { email }
ForgotPasswordVerifyRequest → { email, otp }
ResetPasswordRequest  → { email, new_password, reset_token }
ChangePasswordRequest → { current_password, new_password }

UserResponse          → { uid, email, name?, created_at? }
AuthTokenResponse     → { token, user: UserResponse, message }
```

### EEG Schemas (`schemas/eeg.py`)

```
EEGUploadResponse → { file_id, filename, status, message, uploaded_at }
EEGFileInfo       → { file_id, filename, original_filename, file_size, upload_date, processing_status }
```

### Prediction Schemas (`schemas/prediction.py`)

```
PredictionRequest  → { file_id }
PredictionResult   → { prediction_id, depression_probability, risk_level, confidence, timestamp }
ShapExplanation    → { feature_importance, top_features, base_value, explanation_summary, shap_status }
PredictionResponse → { result: PredictionResult, explanation: ShapExplanation, message }
```

### Admin Schemas (`schemas/admin.py`)

```
AdminLoginRequest    → { email, password }
AdminOTPVerifyRequest → { email, otp }
AddUserRequest       → { full_name, email, role, phone? }
EditUserRequest      → { full_name?, role?, phone?, status? }
UserRecord           → { id, full_name, email, role, phone?, last_active, status }
UserListResponse     → { users: UserRecord[] }
LogEntry             → { id, timestamp, type, user, action, details }
LogsResponse         → { logs: LogEntry[], total_events, user_logins, warnings }
AdminSettingsModel   → { session_timeout, maintenance_mode, email_notifications }
AdminSettingsResponse → { settings: AdminSettingsModel, message }
```

---

## Utility Layer

### Firebase Client (`firebase_client.py`)

- Initializes Firebase Admin SDK using service account JSON
- Exposes `auth_client` (Firebase Auth) and `db_client` (Firestore)
- Provides `check_firebase_connection()` for health checks

### File Handler (`file_handler.py`)

- **`save_uploaded_file(file, dir)`** — saves UploadFile to disk with UUID filename
- **`delete_file(path)`** — removes file from disk
- **`validate_file_extension(name)`** — ensures `.edf` extension
- **`validate_file_size(size, max_mb)`** — checks against size limit
- **`get_file_path(file_id, dir)`** — constructs full disk path

### Logger (`logger.py`)

- Configures structured logging with timestamps
- Provides helper functions: `log_request()`, `log_response()`, `log_database_operation()`

### Request Context (`request_context.py`)

- `RequestContext` dataclass: `request_id`, `request_method`, `request_path`, `user_id`, `status_code`, `response_time_ms`
- Uses Python `contextvars` for per-request scoping
- Provides `elapsed_ms()` for timing calculations

---

## Authentication Architecture

### Clinician Authentication Flow

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────┐
│ 1. POST /signup │───▶│ Create Firebase  │───▶│ Send OTP     │
│   {email, pass} │    │ user + Firestore │    │ via email    │
└─────────────────┘    └──────────────────┘    └──────────────┘
                                                       │
┌─────────────────┐                                    ▼
│ 2. POST         │    ┌──────────────────┐    ┌──────────────┐
│ /verify-otp     │───▶│ Verify OTP code  │───▶│ Mark user    │
│ {email, otp}    │    │                  │    │ verified     │
└─────────────────┘    └──────────────────┘    └──────────────┘
                                                       │
┌─────────────────┐                                    ▼
│ 3. POST         │    ┌──────────────────┐    ┌──────────────┐
│ /login-send-otp │───▶│ Validate creds   │───▶│ Send login   │
│ {email, pass}   │    │ via Firebase REST │    │ OTP          │
└─────────────────┘    └──────────────────┘    └──────────────┘
                                                       │
┌─────────────────┐                                    ▼
│ 4. POST         │    ┌──────────────────┐    ┌──────────────┐
│ /login-verify-  │───▶│ Verify OTP       │───▶│ Return       │
│ otp             │    │ + Firebase sign-in│    │ ID token     │
│ {email,pass,otp}│    └──────────────────┘    └──────────────┘
└─────────────────┘
```

### Admin Authentication Flow

```
┌─────────────────┐    ┌──────────────────┐    ┌──────────────┐
│ POST            │───▶│ Check hardcoded  │───▶│ Send OTP     │
│ /admin/login    │    │ credentials      │    │ via email    │
│ {email, pass}   │    └──────────────────┘    └──────────────┘
└─────────────────┘                                    │
                                                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌──────────────┐
│ POST            │───▶│ Verify OTP       │───▶│ Return admin │
│ /admin/verify-  │    │                  │    │ session token│
│ otp             │    └──────────────────┘    │ (UUID-based) │
│ {email, otp}    │                            └──────────────┘
└─────────────────┘
```

**Admin Token Format:** `admin-<uuid_hex>` (stored in Firestore `admin_sessions` with 24h TTL)

### Password Reset Flow

```
POST /auth/forgot-password           → Send OTP (1 min expiry)
POST /auth/forgot-password/verify-otp → Verify OTP → return reset_token (5 min TTL)
POST /auth/forgot-password/reset      → Validate reset_token → update Firebase password
```

---

## EEG Processing Pipeline

```
Upload (.edf)
    │
    ▼
┌──────────────────┐
│ 1. Validate      │  Extension (.edf only), size (≤50 MB), EDF format (MNE)
│    File           │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 2. Save to Disk  │  UUID filename → uploads/{file_id}.edf
│    + Firestore    │  Metadata → users/{uid}/eeg_files/{file_id}
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 3. Preprocess    │  Read EDF → bandpass + notch filter → segment → STFT/CWT
│    (MNE + NumPy) │  Uses data/preprocessing_ec.py::infer_one_edf()
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 4. Model         │  CNN-Souping model → depression probability (0–1)
│    Inference      │  Confidence score, risk level (low/medium/high)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 5. SHAP          │  DeepExplainer on background data
│    Explanation    │  Per-channel importance values, top-5 channels
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 6. Persist       │  Prediction → users/{uid}/predictions/{pred_id}
│    Results        │  Processing time tracked in seconds
└──────────────────┘
```

---

## Database Design

### Firestore Collections

```
firestore/
├── users/                          # Clinician user profiles
│   └── {uid}/
│       ├── (user document fields)
│       │   ├── uid, email, name
│       │   ├── created_at, last_login
│       │   ├── email_verified
│       │   └── profile_picture_url
│       │
│       ├── eeg_files/              # Sub-collection
│       │   └── {file_id}/
│       │       ├── file_id, filename, original_filename
│       │       ├── file_size, upload_date
│       │       ├── processing_status   # uploaded | processing | completed | error
│       │       └── file_path
│       │
│       └── predictions/            # Sub-collection
│           └── {prediction_id}/
│               ├── prediction_id, file_id
│               ├── depression_probability, confidence, risk_level
│               ├── shap_explanation { feature_importance, top_features, ... }
│               ├── created_at, model_version
│               └── processing_time
│
├── admin_users/                    # Admin-managed user records
│   └── {user_id}/
│       ├── full_name, email, role, phone
│       ├── status (Active | Removed)
│       ├── last_active, created_at
│       └── last_login
│
├── admin_sessions/                 # Admin session tokens
│   └── {admin-token}/
│       ├── email, created_at, expires_at
│       └── (24-hour TTL)
│
├── system_logs/                    # System event log
│   └── {log_id}/
│       ├── id, timestamp, type, user
│       ├── action, details, created_at
│       └── type: info | success | warning | error
│
├── system_config/                  # Singleton settings
│   └── admin_settings/
│       ├── session_timeout (int, minutes)
│       ├── maintenance_mode (bool)
│       ├── email_notifications (bool)
│       └── updated_at
│
├── otp_codes/                      # Temporary OTP storage
│   └── {email}/
│       ├── otp, created_at, expires_at
│       └── attempts (max 3)
│
└── password_reset_tokens/          # Temporary reset tokens
    └── {token}/
        ├── email, created_at, expires_at
        └── used (bool, 5-min TTL)
```

---

## Error Handling

### Error Response Format

All errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "User-friendly error message",
    "status_code": 400,
    "timestamp": "2026-03-13T10:30:00Z"
  }
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK — Request successful |
| 201 | Created — Resource created |
| 400 | Bad Request — Invalid input or expired token |
| 401 | Unauthorized — Missing or invalid auth token |
| 403 | Forbidden — Insufficient permissions |
| 404 | Not Found — Resource doesn't exist |
| 409 | Conflict — Duplicate resource (email exists) |
| 413 | Payload Too Large — File exceeds size limit |
| 422 | Unprocessable Entity — EEG preprocessing failed |
| 500 | Internal Server Error — Unexpected backend error |
| 503 | Service Unavailable — ML model not loaded / DB offline |

### Common Error Codes

| Code | When |
|------|------|
| `MISSING_TOKEN` | No Authorization header |
| `TOKEN_EXPIRED` | Firebase ID token expired |
| `INVALID_TOKEN` | Token verification failed |
| `AUTH_FAILED` | Wrong email/password |
| `EMAIL_EXISTS` | Signup with existing email |
| `OTP_INVALID` | Wrong or expired OTP code |
| `FILE_NOT_FOUND` | EEG file not on disk |
| `INVALID_FILE_TYPE` | Non-.edf file uploaded |
| `MODEL_NOT_LOADED` | ML model unavailable |
| `PREPROCESSING_ERROR` | EEG processing failed |
| `INFERENCE_ERROR` | Model prediction failed |
| `DB_UNAVAILABLE` | Firestore not connected |

---

## Logging & Observability

### Structured Logging

- All logs include timestamps, module name, and log level
- Request/response logs include **X-Request-ID** for correlation
- Auth events log success/failure with request IDs (never token values)
- Database operations log collection, operation type, and execution time (ms)

### System Logs (Admin)

System events are recorded to the `system_logs` Firestore collection:

- **User logins** (clinician and admin)
- **Password changes** and resets
- **User management** actions (add, edit, remove, restore)
- **Settings changes**
- Types: `info`, `success`, `warning`, `error`

### Health Monitoring

| Endpoint | Checks |
|----------|--------|
| `/health` | API running + uptime percentage |
| `/health/model` | Model loaded, version (v2.1.0), uptime |
| `/health/firebase` | Firestore connection status |
| `/health/system-status` | Combined: API + DB + Model + clinician metrics |

---

## Deployment Architecture

### Local Development

```bash
# Backend (port 8000)
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Frontend (port 8080)
npm run dev
```

### Production Deployment

```
┌─────────────────────────────────────────────────────┐
│               Firebase Hosting                       │
│           (Frontend: React static build)             │
└────────────────────┬────────────────────────────────┘
                     │ HTTPS
                     ▼
┌─────────────────────────────────────────────────────┐
│              Google Cloud Run                        │
│           (Backend: FastAPI container)                │
│  • Auto-scaling (serverless)                         │
│  • Environment variables via Cloud Run config        │
│  • Firebase credentials via secret manager           │
└────────────────────┬────────────────────────────────┘
                     │
            ┌────────┴────────┐
            ▼                 ▼
      ┌──────────┐     ┌──────────┐
      │ Firebase │     │ Firebase │
      │   Auth   │     │ Firestore│
      └──────────┘     └──────────┘
```

### Environment Variables (Production)

Set via Google Cloud Run environment configuration:

- `FIREBASE_CREDENTIALS_PATH` → path to mounted service account
- `FIREBASE_API_KEY` → Firebase Web API key
- `ALLOWED_ORIGINS` → production frontend URL
- `SMTP_EMAIL` / `SMTP_PASSWORD` → production email credentials
- `DEBUG=False`
- `MODEL_PATH` / `SHAP_BG_PATH` → paths within container

---

## Security Summary

| Layer | Mechanism |
|-------|-----------|
| **Authentication** | Firebase Auth (clinician) + hardcoded credentials (admin) |
| **2FA** | Email-based OTP for all logins (5-min expiry, 3 attempts) |
| **Authorization** | Role-based: `clinician` (Firebase token), `admin` (session token) |
| **Token Management** | Firebase ID tokens (clinician), UUID session tokens (admin, 24h TTL) |
| **Password Security** | Firebase Auth (bcrypt), min 8 chars for new passwords |
| **Data Isolation** | Users can only access their own data (Firestore sub-collections) |
| **Input Validation** | Pydantic models with field constraints on all endpoints |
| **Transport** | HTTPS/TLS in production (Cloud Run) |
| **Error Safety** | Stack traces logged server-side only; user-friendly messages returned |
