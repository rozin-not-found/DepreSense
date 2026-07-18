# DepreSense — API Documentation

> **Base URL (Local):** `http://localhost:8000`  
> **Base URL (Production):** `https://depresense-backend-xxxxx.run.app`  
> **API Docs (Swagger):** `http://localhost:8000/docs`  
> **Last Updated:** March 2026

---

## Table of Contents

1. [Authentication](#authentication)
2. [Authentication Endpoints](#1-authentication-endpoints)
3. [EEG File Endpoints](#2-eeg-file-endpoints)
4. [Prediction Endpoints](#3-prediction-endpoints)
5. [Admin Endpoints](#4-admin-endpoints)
6. [Health Check Endpoints](#5-health-check-endpoints)
7. [Error Reference](#6-error-reference)
8. [Status Codes](#7-status-codes)
9. [Request Examples](#8-request-examples)

---

## Authentication

### Clinician Endpoints

All clinician endpoints (except signup/login/OTP) require a **Firebase ID token**:

```
Authorization: Bearer <firebase_id_token>
Content-Type: application/json
```

### Admin Endpoints

Admin-protected endpoints require an **admin session token**:

```
Authorization: Bearer <admin_session_token>
Content-Type: application/json
```

Admin tokens are UUID-based (`admin-<hex>`) and have a **24-hour TTL**.

---

## 1. Authentication Endpoints

### 1.1 Clinician Signup

```
POST /auth/signup
```

Creates a new Firebase user and sends a 6-digit OTP verification email.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "password": "SecurePass123!",
  "name": "Dr. Jane Smith"
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `email` | string | Valid email, required |
| `password` | string | 6–128 chars, required |
| `name` | string | 1–100 chars, required |

**Response (201):**
```json
{
  "message": "Account created. Please check your email for the verification code.",
  "email": "clinician@example.com",
  "status": "awaiting_otp"
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `EMAIL_EXISTS` | 409 | Email already registered |
| `OTP_STORE_FAILED` | 503 | Failed to store OTP |
| `EMAIL_SEND_FAILED` | 503 | SMTP email delivery failed |
| `SERVICE_UNAVAILABLE` | 503 | Firebase SDK not initialized |

---

### 1.2 Verify Email OTP (Signup)

```
POST /auth/verify-otp
```

Verifies the OTP sent during signup and marks the user as email-verified.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "otp": "482916"
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `email` | string | Valid email |
| `otp` | string | Exactly 6 digits (`^\d{6}$`) |

**Response (200):**
```json
{
  "message": "Email verified successfully. You can now log in.",
  "status": "verified"
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `OTP_INVALID` | 400 | Wrong code, expired, or max attempts exceeded |

---

### 1.3 Resend OTP

```
POST /auth/resend-otp
```

Deletes any existing OTP and sends a fresh one.

**Request Body:**
```json
{
  "email": "clinician@example.com"
}
```

**Response (200):**
```json
{
  "message": "A new verification code has been sent to your email."
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `USER_NOT_FOUND` | 404 | No account with this email |
| `OTP_STORE_FAILED` | 503 | Failed to store OTP |
| `EMAIL_SEND_FAILED` | 503 | Email delivery failed |

---

### 1.4 Login (Direct)

```
POST /auth/login
```

Direct login without OTP — returns a Firebase ID token immediately.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGciOiJSUzI1NiIs...",
  "user": {
    "uid": "abc123def456",
    "email": "clinician@example.com",
    "name": "Dr. Jane Smith",
    "created_at": "2026-03-10T14:30:00Z"
  },
  "message": "Login successful"
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `AUTH_FAILED` | 401 | Invalid email or password |
| `USER_NOT_FOUND` | 404 | No account with this email |
| `SERVICE_UNAVAILABLE` | 503 | Firebase unavailable |

---

### 1.5 Login with OTP — Step 1: Send OTP

```
POST /auth/login-send-otp
```

Validates credentials via Firebase REST API, then sends an OTP for 2FA.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "password": "SecurePass123!"
}
```

**Response (200):**
```json
{
  "message": "Verification code sent to your email.",
  "email": "clinician@example.com",
  "status": "otp_sent"
}
```

---

### 1.6 Login with OTP — Step 2: Verify OTP

```
POST /auth/login-verify-otp
```

Completes 2FA login by verifying the OTP and returning an ID token.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "password": "SecurePass123!",
  "otp": "482916"
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `email` | string | Valid email |
| `password` | string | min 1 char |
| `otp` | string | Exactly 6 digits |

**Response (200):**
```json
{
  "token": "eyJhbGciOiJSUzI1NiIs...",
  "user": {
    "uid": "abc123def456",
    "email": "clinician@example.com",
    "name": "Dr. Jane Smith",
    "created_at": "2026-03-10T14:30:00Z"
  },
  "message": "Login successful"
}
```

---

### 1.7 Get Current User

```
GET /auth/me
Authorization: Bearer <token>
```

Returns the authenticated user's profile from Firestore.

**Response (200):**
```json
{
  "uid": "abc123def456",
  "email": "clinician@example.com",
  "name": "Dr. Jane Smith",
  "created_at": "2026-03-10T14:30:00Z"
}
```

---

### 1.8 Logout

```
POST /auth/logout
Authorization: Bearer <token>
```

Revokes the user's Firebase refresh tokens server-side.

**Response (200):**
```json
{
  "message": "Logged out successfully"
}
```

---

### 1.9 Forgot Password — Step 1: Send OTP

```
POST /auth/forgot-password
```

Verifies the email exists and sends an OTP (1-minute expiry).

**Request Body:**
```json
{
  "email": "clinician@example.com"
}
```

**Response (200):**
```json
{
  "message": "Verification code sent to your email.",
  "email": "clinician@example.com",
  "status": "otp_sent"
}
```

---

### 1.10 Forgot Password — Step 2: Verify OTP

```
POST /auth/forgot-password/verify-otp
```

Verifies the OTP and returns a one-time `reset_token` (5-minute TTL).

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "otp": "482916"
}
```

**Response (200):**
```json
{
  "message": "OTP verified successfully. You can now reset your password.",
  "email": "clinician@example.com",
  "reset_token": "a1b2c3d4e5f6...",
  "status": "verified"
}
```

---

### 1.11 Forgot Password — Step 3: Reset Password

```
POST /auth/forgot-password/reset
```

Sets a new password using the reset token from Step 2.

**Request Body:**
```json
{
  "email": "clinician@example.com",
  "new_password": "NewSecurePass456!",
  "reset_token": "a1b2c3d4e5f6..."
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `email` | string | Valid email |
| `new_password` | string | 8–128 chars |
| `reset_token` | string | From Step 2 response |

**Response (200):**
```json
{
  "message": "Password has been reset successfully. You can now log in with your new password.",
  "status": "reset_complete"
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `INVALID_TOKEN` | 400 | Token doesn't exist |
| `TOKEN_MISMATCH` | 400 | Token belongs to different email |
| `TOKEN_EXPIRED` | 400 | Token's 5-minute TTL exceeded |
| `TOKEN_USED` | 400 | Token already consumed |
| `RESET_ERROR` | 500 | Firebase password update failed |

---

### 1.12 Change Password (Authenticated)

```
POST /auth/change-password
Authorization: Bearer <token>
```

Allows a logged-in user to change their password.

**Request Body:**
```json
{
  "current_password": "OldPass123!",
  "new_password": "NewPass456!"
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `current_password` | string | min 1 char |
| `new_password` | string | 8–128 chars |

**Response (200):**
```json
{
  "message": "Password updated successfully."
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `WRONG_PASSWORD` | 401 | Current password incorrect |
| `UPDATE_ERROR` | 500 | Firebase update failed |

---

## 2. EEG File Endpoints

### 2.1 Upload EEG File

```
POST /eeg/upload
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

Uploads a `.edf` EEG recording file.

**Request Body:** `FormData` with `file` field (binary `.edf`)

**Response (201):**
```json
{
  "file_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "filename": "a1b2c3d4-e5f6-7890-abcd-ef1234567890.edf",
  "status": "uploaded",
  "message": "File uploaded successfully",
  "uploaded_at": "2026-03-13T10:30:00Z"
}
```

**Validation Rules:**
- Only `.edf` files accepted
- Maximum file size: 50 MB (configurable)
- Must be a valid EDF recording (verified by MNE)

**Errors:**
| Code | Status | When |
|------|--------|------|
| `INVALID_FILE_TYPE` | 400 | Non-.edf extension |
| `FILE_TOO_LARGE` | 413 | Exceeds 50 MB limit |
| `INVALID_EDF` | 400 | Not a valid EDF recording |
| `UPLOAD_FAILED` | 500 | Disk save failed |

---

### 2.2 List All EEG Files

```
GET /eeg/files
Authorization: Bearer <token>
```

Returns all EEG files uploaded by the authenticated user.

**Response (200):**
```json
[
  {
    "file_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "filename": "a1b2c3d4.edf",
    "original_filename": "patient_eeg_recording.edf",
    "file_size": 1048576,
    "upload_date": "2026-03-13T10:30:00Z",
    "processing_status": "completed"
  }
]
```

**Processing Status Values:** `uploaded` | `processing` | `completed` | `error`

---

### 2.3 Get Specific EEG File

```
GET /eeg/files/{file_id}
Authorization: Bearer <token>
```

**Response (200):**
```json
{
  "file_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "filename": "a1b2c3d4.edf",
  "original_filename": "patient_eeg_recording.edf",
  "file_size": 1048576,
  "upload_date": "2026-03-13T10:30:00Z",
  "processing_status": "completed"
}
```

---

### 2.4 Delete EEG File

```
DELETE /eeg/files/{file_id}
Authorization: Bearer <token>
```

Removes the file from disk and deletes its Firestore metadata.

**Response (200):**
```json
{
  "message": "File deleted successfully"
}
```

---

## 3. Prediction Endpoints

### 3.1 Run Prediction

```
POST /predictions/predict
Authorization: Bearer <token>
```

Runs the full depression detection pipeline on an uploaded EEG file: preprocess → model inference → SHAP explanation.

**Request Body:**
```json
{
  "file_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

**Response (201):**
```json
{
  "result": {
    "prediction_id": "pred-abc123",
    "depression_probability": 0.85,
    "risk_level": "high",
    "confidence": 0.92,
    "timestamp": "2026-03-13T10:35:00Z"
  },
  "explanation": {
    "feature_importance": {
      "Cz": 0.45,
      "F7": 0.38,
      "Fz": 0.32,
      "P4": 0.28,
      "C4": 0.25
    },
    "top_features": ["Cz", "F7", "Fz", "P4", "C4"],
    "base_value": 0.5,
    "explanation_summary": "High theta band activity in frontal regions...",
    "shap_status": "success"
  },
  "message": "Prediction completed successfully"
}
```

**Risk Level Mapping:**
| Probability | Risk Level |
|-------------|-----------|
| 0.0 – 0.3 | `low` |
| 0.3 – 0.7 | `medium` |
| 0.7 – 1.0 | `high` |

**Errors:**
| Code | Status | When |
|------|--------|------|
| `MODEL_NOT_LOADED` | 503 | ML model not available |
| `FILE_NOT_FOUND` | 404 | File ID doesn't exist or not on disk |
| `PREPROCESSING_ERROR` | 422 | EEG preprocessing failed |
| `INFERENCE_ERROR` | 500 | Model prediction failed |

> **Note:** If SHAP computation fails, the prediction still returns successfully with `shap_status: "error"` and an empty explanation.

---

### 3.2 Get Prediction History

```
GET /predictions/history
Authorization: Bearer <token>
```

Returns all past predictions for the authenticated user (most recent first, max 50).

**Response (200):**
```json
[
  {
    "result": {
      "prediction_id": "pred-abc123",
      "depression_probability": 0.85,
      "risk_level": "high",
      "confidence": 0.92,
      "timestamp": "2026-03-13T10:35:00Z"
    },
    "explanation": {
      "feature_importance": {...},
      "top_features": [...],
      "base_value": 0.5,
      "explanation_summary": "...",
      "shap_status": "success"
    },
    "message": "Historical prediction"
  }
]
```

---

### 3.3 Get Specific Prediction

```
GET /predictions/{prediction_id}
Authorization: Bearer <token>
```

**Response (200):** Same structure as a single prediction response.

**Errors:**
| Code | Status | When |
|------|--------|------|
| `PREDICTION_NOT_FOUND` | 404 | Prediction ID doesn't exist |

---

## 4. Admin Endpoints

### 4.1 Admin Login — Send OTP

```
POST /admin/login
```

Validates hardcoded admin credentials and sends an OTP (1-minute expiry).

**Request Body:**
```json
{
  "email": "admin@example.com",
  "password": "adminpassword"
}
```

**Response (200):**
```json
{
  "message": "Verification code sent to your email.",
  "email": "admin@example.com",
  "status": "otp_sent"
}
```

---

### 4.2 Admin Login — Verify OTP

```
POST /admin/verify-otp
```

Verifies the OTP and returns an admin session token (24-hour TTL).

**Request Body:**
```json
{
  "email": "admin@example.com",
  "otp": "482916"
}
```

**Response (200):**
```json
{
  "token": "admin-a1b2c3d4e5f6789012345678abcdef01",
  "user": {
    "uid": "admin",
    "email": "admin@example.com",
    "name": "System Administrator"
  },
  "message": "Admin login successful"
}
```

---

### 4.3 List Users

```
GET /admin/users?status_filter=Active
Authorization: Bearer <admin_token>
```

| Parameter | Type | Default | Values |
|-----------|------|---------|--------|
| `status_filter` | query string | `Active` | `Active`, `Removed` |

**Response (200):**
```json
{
  "users": [
    {
      "id": "A1B2C3D4",
      "full_name": "Dr. Jane Smith",
      "email": "jane@clinic.com",
      "role": "Clinician",
      "phone": "+60123456789",
      "last_active": "2026-03-13 10:30:00",
      "status": "Active"
    }
  ]
}
```

> **Note:** The `last_active` field always contains a timestamp. If the user has never logged in, it falls back to the account creation timestamp.

---

### 4.4 Add User

```
POST /admin/users
Authorization: Bearer <admin_token>
```

**Request Body:**
```json
{
  "full_name": "Dr. John Doe",
  "email": "john@clinic.com",
  "role": "Clinician",
  "phone": "+60198765432"
}
```

| Field | Type | Constraints |
|-------|------|-------------|
| `full_name` | string | 1–100 chars, required |
| `email` | string | Valid email, required |
| `role` | string | `Clinician` or `Admin`, required |
| `phone` | string | Optional |

**Response (201):**
```json
{
  "id": "E5F67890",
  "full_name": "Dr. John Doe",
  "email": "john@clinic.com",
  "role": "Clinician",
  "phone": "+60198765432",
  "last_active": "2026-03-13 10:30:00",
  "status": "Active"
}
```

**Errors:**
| Code | Status | When |
|------|--------|------|
| `INVALID_ROLE` | 400 | Role not Clinician or Admin |
| `EMAIL_EXISTS` | 409 | Email already in use |

---

### 4.5 Edit User

```
PUT /admin/users/{user_id}
Authorization: Bearer <admin_token>
```

**Request Body** (all fields optional):
```json
{
  "full_name": "Dr. Jane Smith-Jones",
  "role": "Admin",
  "phone": "+60111222333",
  "status": "Active"
}
```

**Response (200):** Returns the updated `UserRecord`.

---

### 4.6 Remove User (Soft Delete)

```
DELETE /admin/users/{user_id}
Authorization: Bearer <admin_token>
```

Changes the user's status to `Removed` (does not delete from database).

**Response (200):**
```json
{
  "message": "User Dr. Jane Smith has been removed.",
  "user_id": "A1B2C3D4"
}
```

---

### 4.7 Restore User

```
POST /admin/users/{user_id}/restore
Authorization: Bearer <admin_token>
```

Restores a removed user back to `Active` status.

**Response (200):**
```json
{
  "message": "User Dr. Jane Smith has been restored.",
  "user_id": "A1B2C3D4"
}
```

---

### 4.8 Get System Logs

```
GET /admin/logs
Authorization: Bearer <admin_token>
```

Returns the latest 100 system log entries with 24-hour statistics.

**Response (200):**
```json
{
  "logs": [
    {
      "id": "log-uuid-here",
      "timestamp": "2026-03-13 10:30:00",
      "type": "info",
      "user": "Dr. Jane Smith",
      "action": "Login successful",
      "details": "User authenticated via email/OTP: jane@clinic.com"
    }
  ],
  "total_events": 15,
  "user_logins": 5,
  "warnings": 2
}
```

**Log Types:** `info` | `success` | `warning` | `error`

---

### 4.9 Create Log Entry

```
POST /admin/logs?log_type=info&user=Admin&action=Test&details=Test+log
Authorization: Bearer <admin_token>
```

Manually creates a system log entry.

---

### 4.10 Get Admin Settings

```
GET /admin/settings
Authorization: Bearer <admin_token>
```

**Response (200):**
```json
{
  "settings": {
    "session_timeout": 30,
    "maintenance_mode": false,
    "email_notifications": true
  },
  "message": "Settings retrieved successfully"
}
```

---

### 4.11 Update Admin Settings

```
PUT /admin/settings
Authorization: Bearer <admin_token>
```

**Request Body:**
```json
{
  "session_timeout": 60,
  "maintenance_mode": false,
  "email_notifications": true
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `session_timeout` | integer | 30 | Session timeout in minutes |
| `maintenance_mode` | boolean | false | Enable/disable maintenance mode |
| `email_notifications` | boolean | true | Enable/disable email notifications |

**Response (200):**
```json
{
  "settings": {
    "session_timeout": 60,
    "maintenance_mode": false,
    "email_notifications": true
  },
  "message": "Settings saved successfully"
}
```

---

### 4.12 Check Maintenance Status

```
GET /admin/maintenance-status
```

**No authentication required.** Used by the frontend to check if the system is under maintenance before allowing login.

**Response (200):**
```json
{
  "maintenance_mode": false,
  "message": "System is operational."
}
```

---

## 5. Health Check Endpoints

### 5.1 API Health

```
GET /health
```

**Response (200):**
```json
{
  "status": "operational",
  "uptime": "99.9%",
  "version": "1.0.0"
}
```

### 5.2 Model Status

```
GET /health/model
```

**Response (200):**
```json
{
  "model_loaded": true,
  "modelStatus": "operational",
  "modelVersion": "v2.1.0",
  "uptime": "99.9%"
}
```

### 5.3 Firebase Status

```
GET /health/firebase
```

**Response (200):**
```json
{
  "firebase_connected": true,
  "databaseStatus": "operational",
  "uptime": "99.9%"
}
```

### 5.4 Combined System Status

```
GET /health/system-status
Authorization: Bearer <token>
```

Returns combined system health plus per-clinician analysis metrics.

**Response (200):**
```json
{
  "api": {
    "status": "operational",
    "uptime": "99.9%"
  },
  "database": {
    "status": "operational",
    "uptime": "99.9%"
  },
  "model": {
    "status": "operational",
    "uptime": "99.9%",
    "version": "v2.1.0"
  },
  "metrics": {
    "totalAnalysesToday": 3,
    "avgProcessingTime": 5.7,
    "modelVersion": "v2.1.0"
  }
}
```

---

## 6. Error Reference

### Error Response Format

All error responses follow this consistent JSON structure:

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

### Complete Error Code Reference

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `MISSING_TOKEN` | 401 | No Authorization header provided |
| `TOKEN_EXPIRED` | 401 | Firebase ID token has expired |
| `TOKEN_REVOKED` | 401 | Token has been revoked (logout) |
| `INVALID_TOKEN` | 401 | Token verification failed |
| `AUTH_FAILED` | 401 | Wrong email or password |
| `AUTH_ERROR` | 401 | General authentication failure |
| `WRONG_PASSWORD` | 401 | Current password incorrect (change password) |
| `LOGIN_ERROR` | 401 | Login failed after OTP verification |
| `INVALID_CREDENTIALS` | 401 | Invalid admin credentials |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `USER_NOT_FOUND` | 404 | No account with this email |
| `FILE_NOT_FOUND` | 404 | EEG file not found |
| `PREDICTION_NOT_FOUND` | 404 | Prediction not found |
| `INVALID_FILE_TYPE` | 400 | Non-.edf file uploaded |
| `INVALID_EDF` | 400 | Not a valid EDF recording |
| `INVALID_ROLE` | 400 | Role not Clinician or Admin |
| `OTP_INVALID` | 400 | Wrong/expired OTP or max attempts |
| `INVALID_TOKEN` | 400 | Reset token invalid |
| `TOKEN_MISMATCH` | 400 | Reset token doesn't match email |
| `TOKEN_EXPIRED` | 400 | Reset token TTL exceeded |
| `TOKEN_USED` | 400 | Reset token already consumed |
| `EMAIL_EXISTS` | 409 | Email already registered |
| `FILE_TOO_LARGE` | 413 | File exceeds size limit |
| `PREPROCESSING_ERROR` | 422 | EEG preprocessing failed |
| `SIGNUP_ERROR` | 500 | Account creation failed |
| `FETCH_USER_ERROR` | 500 | Failed to retrieve user profile |
| `LOGOUT_ERROR` | 500 | Failed to revoke tokens |
| `UPLOAD_FAILED` | 500 | File save to disk failed |
| `INFERENCE_ERROR` | 500 | Model prediction failed |
| `RESET_ERROR` | 500 | Password reset failed |
| `UPDATE_ERROR` | 500 | Password update failed |
| `CREATE_ERROR` | 500 | User creation failed |
| `LIST_ERROR` | 500 | Failed to list users |
| `DELETE_ERROR` | 500 | User removal failed |
| `RESTORE_ERROR` | 500 | User restoration failed |
| `LOGS_ERROR` | 500 | Failed to retrieve logs |
| `SETTINGS_ERROR` | 500 | Failed to save settings |
| `TOKEN_STORE_FAILED` | 500 | Failed to store reset token |
| `TOKEN_LOOKUP_ERROR` | 500 | Failed to verify reset token |
| `INTERNAL_SERVER_ERROR` | 500 | Unhandled server error |
| `SERVICE_UNAVAILABLE` | 503 | Firebase/Auth service unavailable |
| `MODEL_NOT_LOADED` | 503 | ML model not loaded |
| `DB_UNAVAILABLE` | 503 | Firestore not connected |
| `OTP_STORE_FAILED` | 503 | Failed to store OTP |
| `EMAIL_SEND_FAILED` | 503 | Email delivery failed |

---

## 7. Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK — Request successful |
| 201 | Created — Resource created successfully |
| 400 | Bad Request — Invalid input, expired token, or malformed data |
| 401 | Unauthorized — Missing, invalid, or expired auth token |
| 403 | Forbidden — Valid token but insufficient permissions |
| 404 | Not Found — Resource doesn't exist or access denied |
| 409 | Conflict — Duplicate resource (e.g., email already registered) |
| 413 | Payload Too Large — File exceeds the upload size limit |
| 422 | Unprocessable Entity — Valid input but processing failed |
| 500 | Internal Server Error — Unexpected backend error |
| 503 | Service Unavailable — External dependency unavailable |

---

## 8. Request Examples

### Using curl

```bash
# 1. Clinician Signup
curl -X POST http://localhost:8000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"dr.smith@clinic.com","password":"SecurePass123!","name":"Dr. Smith"}'

# 2. Verify OTP
curl -X POST http://localhost:8000/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"email":"dr.smith@clinic.com","otp":"482916"}'

# 3. Login (2FA Step 1)
curl -X POST http://localhost:8000/auth/login-send-otp \
  -H "Content-Type: application/json" \
  -d '{"email":"dr.smith@clinic.com","password":"SecurePass123!"}'

# 4. Login (2FA Step 2)
curl -X POST http://localhost:8000/auth/login-verify-otp \
  -H "Content-Type: application/json" \
  -d '{"email":"dr.smith@clinic.com","password":"SecurePass123!","otp":"159263"}'

# 5. Upload EEG file
curl -X POST http://localhost:8000/eeg/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@patient_recording.edf"

# 6. Run prediction
curl -X POST http://localhost:8000/predictions/predict \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"file_id":"a1b2c3d4-e5f6-7890-abcd-ef1234567890"}'

# 7. Get prediction history
curl http://localhost:8000/predictions/history \
  -H "Authorization: Bearer <token>"

# 8. Admin login
curl -X POST http://localhost:8000/admin/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"adminpassword"}'

# 9. List users (admin)
curl http://localhost:8000/admin/users?status_filter=Active \
  -H "Authorization: Bearer <admin_token>"

# 10. Health check
curl http://localhost:8000/health
```

### Using JavaScript (Fetch API)

```javascript
// Login with OTP (Step 1)
const loginRes = await fetch('http://localhost:8000/auth/login-send-otp', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'dr.smith@clinic.com',
    password: 'SecurePass123!'
  })
});

// Login with OTP (Step 2)
const verifyRes = await fetch('http://localhost:8000/auth/login-verify-otp', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'dr.smith@clinic.com',
    password: 'SecurePass123!',
    otp: '159263'
  })
});
const { token } = await verifyRes.json();

// Upload EEG File
const formData = new FormData();
formData.append('file', edfFileBlob, 'recording.edf');
const uploadRes = await fetch('http://localhost:8000/eeg/upload', {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${token}` },
  body: formData
});
const { file_id } = await uploadRes.json();

// Run Prediction
const predRes = await fetch('http://localhost:8000/predictions/predict', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ file_id })
});
const prediction = await predRes.json();
console.log(`Depression probability: ${prediction.result.depression_probability}`);
console.log(`Risk level: ${prediction.result.risk_level}`);
console.log(`Top EEG channels: ${prediction.explanation.top_features.join(', ')}`);
```
