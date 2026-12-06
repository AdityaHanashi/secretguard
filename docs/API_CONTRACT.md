# SecretGuard API Contract & Integration Specification

> **Status:** Proposal for Backend Implementation  
> **Target Frontend:** Phase 11 (`SecretGuard Web Console`)  
> **Audience:** Backend Engineering Team  
> **Note:** Any changes or amendments to endpoints, request payloads, or schemas must be coordinated with the frontend team and reflected in [`src/lib/providers/httpClient.ts`](../src/lib/providers/httpClient.ts) and [`src/types/index.ts`](../src/types/index.ts).

---

## 1. Architecture Overview

SecretGuard operates on a **zero-trust, cookie-based session model**:
- **Authentication Session:** Stored strictly in an HTTP-only, Secure, `SameSite=Lax` cookie (named `sg_session` or similar). The frontend never sees, parses, or stores raw access tokens, refresh tokens, or user passwords in browser storage (`localStorage` or `sessionStorage`).
- **Fetch Transport:** Every frontend HTTP request includes `credentials: "include"`.
- **CORS Requirements:** The backend must explicitly permit the frontend origin (e.g., `http://localhost:5173`) with `Access-Control-Allow-Credentials: true`. Wildcards (`*`) are disallowed by browsers when credentials are included.
- **Serialization:** UTF-8 encoded `application/json` for all requests and responses.
- **Timestamps:** Standard ISO-8601 UTC strings (e.g., `2026-10-16T12:00:00Z`).

---

## 2. Authentication Flow Diagram

```text
[ Browser / Frontend ]                   [ SecretGuard Backend ]               [ OAuth Provider (Google / GitHub) ]
        |                                          |                                           |
        | 1. Click "Continue with Provider"        |                                           |
        |----------------------------------------->|                                           |
        |    GET /auth/{provider}?returnTo=/path   |                                           |
        |                                          | 2. Generate cryptographically random      |
        |                                          |    OAuth `state` cookie/param             |
        |                                          | 3. Redirect (302) to Provider Auth URL    |
        |<-----------------------------------------|------------------------------------------>|
        |                                                                                      |
        | 4. User signs in on Provider Consent Page                                            |
        |------------------------------------------------------------------------------------->|
        |                                                                                      |
        | 5. Provider redirects back with `code` & `state` to backend callback                 |
        |----------------------------------------->|                                           |
        |                                          | 6. Validate `state` against session       |
        |                                          | 7. Exchange `code` for provider token     |
        |                                          | 8. Fetch user identity (name, email, etc.)|
        |                                          | 9. Set httpOnly Session Cookie            |
        |                                          | 10. Redirect (302) to Frontend Callback:  |
        |                                          |     /auth/callback?status=success         |
        |                                          |     &returnTo=/validated/path             |
        |<-----------------------------------------|                                           |
        |                                          |                                           |
        | 11. /auth/callback receives parameters   |                                           |
        |     Calls GET /auth/me to fetch session  |                                           |
        |----------------------------------------->|                                           |
        |     <200 OK: User JSON Payload>          |                                           |
        |<-----------------------------------------|                                           |
        | 12. Client navigates to returnTo path    |                                           |
```

### Callback Error Redirects
If OAuth verification fails or the user cancels, the backend redirects to:
`{FRONTEND_URL}/auth/callback?status=error&reason=<REASON>`

Supported `reason` values:
- `access_denied`: User cancelled or declined authorization
- `provider_error`: Third-party provider returned a non-200 failure
- `state_mismatch`: CSRF state verification failure
- `server_error`: Internal backend session establishment failure
- `unknown`: Unspecified fallback error

---

## 3. Standard Error Response Envelope

All non-`2xx` error responses must return the following JSON envelope:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Invalid repository URL format provided."
  }
}
```

### Standard HTTP Status Codes
| Status Code | Meaning | Typical Usage |
|:---|:---|:---|
| **200 OK** | Success | Entity returned |
| **201 Created** | Resource Created | Scan session started or rule created |
| **204 No Content** | Success with No Payload | Deletion or logout successful |
| **400 Bad Request** | Validation Failure | Invalid URL format, missing fields |
| **401 Unauthorized** | Unauthenticated | Session missing or expired; triggers frontend redirect to `/login` |
| **403 Forbidden** | Access Denied | Calling `/github/repos` without an active GitHub session |
| **404 Not Found** | Resource Missing | Scan or finding ID not found |
| **429 Too Many Requests**| Rate Limit | Triggered when request limits are exceeded |
| **500 / 502 / 503** | Server Error | Internal backend or scanner engine outage |

---

## 4. API Endpoint Specifications

| Method | Endpoint Path | Auth Required | Request Payload | Success Response | Error Responses | Description |
|:---|:---|:---|:---|:---|:---|:---|
| **GET** | `/auth/me` | Yes | *None* | `200 OK`: `User` | `401 Unauthorized` | Checks active session cookie and returns current user details. |
| **POST** | `/auth/demo` | No | *None* | `200 OK`: `User` | `500 Server Error` | Establishes a sandbox demo session cookie. |
| **POST** | `/auth/logout` | Yes | *None* | `204 No Content` | `401 Unauthorized` | Invalidates session and clears `httpOnly` cookie. |
| **GET** | `/github/repos` | Yes (GitHub OAuth) | *None* | `200 OK`: `RepoSummary[]` | `401`, `403 Forbidden` | Lists repositories for the authenticated GitHub developer. |
| **GET** | `/scans` | Yes | *None* | `200 OK`: `Scan[]` | `401 Unauthorized` | Retrieves list of all scan sessions. |
| **POST** | `/scans` | Yes | `{ "repoUrl": "string" }` | `201 Created`: `Scan` | `400 Validation`, `401` | Initiates a background repository AST scan. |
| **GET** | `/scans/:id` | Yes | *None* | `200 OK`: `Scan` | `401`, `404 Not Found` | Retrieves real-time status and findings of a scan. |
| **PATCH** | `/scans/:scanId/findings/:findingId` | Yes | `{ "status": "FindingStatus" }` | `200 OK`: `Finding` | `400`, `401`, `404` | Updates review status of an intercepted finding (`open`, `fixed`, `ignored`, `reopened`). |
| **DELETE**| `/scans` | Yes | *None* | `204 No Content` | `401 Unauthorized` | Purges all scan history. |
| **GET** | `/dashboard/stats` | Yes | *None* | `200 OK`: `DashboardStats` | `401 Unauthorized` | Summarized vulnerability counts and metrics. |
| **GET** | `/rules` | Yes | *None* | `200 OK`: `Rule[]` | `401 Unauthorized` | Lists active heuristic detection rules. |
| **GET** | `/rules/:id` | Yes | *None* | `200 OK`: `Rule` | `401`, `404 Not Found` | Retrieves a single rule definition. |
| **POST** | `/rules` | Yes | `Omit<Rule, 'id'>` | `201 Created`: `Rule` | `400`, `401 Unauthorized`| Creates a custom detection rule. |
| **PATCH** | `/rules/:id` | Yes | `Partial<Rule>` | `200 OK`: `Rule` | `400`, `401`, `404` | Updates an existing detection rule. |
| **DELETE**| `/rules/:id` | Yes | *None* | `204 No Content` | `401`, `404 Not Found` | Deletes a heuristic rule. |
| **GET** | `/settings` | Yes | *None* | `200 OK`: `SettingsData` | `401 Unauthorized` | Fetches notification & quarantine configuration. |
| **PUT** | `/settings` | Yes | `Partial<SettingsData>` | `200 OK`: `SettingsData` | `400`, `401 Unauthorized`| Updates security alert settings. |

---

## 5. Domain Entity JSON Shapes

The JSON keys and union values must strictly align with [`src/types/index.ts`](../src/types/index.ts).

### User
```json
{
  "id": "usr_7f8a9b2c",
  "name": "Alex Morgan",
  "email": "alex.morgan@example.com",
  "avatarUrl": "https://images.unsplash.com/photo-1534528741775-53994a69daeb",
  "demoRole": "Lead Security Operations Engineer",
  "authProvider": "google",
  "githubUsername": null
}
```
*Note: `authProvider` must be one of `"google" | "github" | "demo"`.*

### Finding
```json
{
  "id": "fnd-101",
  "type": "AWS Access Key",
  "severity": "critical",
  "file": ".env.production",
  "line": 14,
  "commitHash": "7b2a9f1",
  "maskedValue": "AKIA****************5X2A",
  "status": "open",
  "remediationSteps": [
    "Revoke the exposed key in the AWS IAM Console immediately.",
    "Audit CloudTrail for unauthorized API requests.",
    "Migrate to AWS Secrets Manager."
  ],
  "detectedAt": "2026-10-14T14:22:10Z"
}
```
*Note: `severity` is `"critical" | "high" | "medium" | "low"`. `status` is `"open" | "fixed" | "ignored" | "reopened"`.*

### Scan
```json
{
  "id": "scan-9901",
  "repoUrl": "https://github.com/acme-corp/payment-service",
  "repoName": "acme-corp/payment-service",
  "status": "completed",
  "progress": 100,
  "currentStepText": "Scan completed successfully.",
  "startedAt": "2026-10-16T10:00:00Z",
  "completedAt": "2026-10-16T10:00:18Z",
  "totalFindings": 2,
  "criticalCount": 1,
  "highCount": 1,
  "mediumCount": 0,
  "lowCount": 0,
  "findings": []
}
```
*Note: `status` is `"idle" | "scanning" | "analyzing" | "completed" | "failed"`.*

### RepoSummary
```json
{
  "id": "repo-101",
  "fullName": "acme-corp/payment-service",
  "description": "PCI-DSS tokenization service and Stripe webhook consumer.",
  "language": "TypeScript",
  "updatedAt": "2 hours ago",
  "defaultBranch": "main",
  "isPrivate": false
}
```

### Rule
```json
{
  "id": "rule-aws",
  "name": "AWS Access Key & Secret",
  "category": "Cloud Infrastructure",
  "patternMask": "AKIA[0-9A-Z]{16}",
  "entropyCheck": true,
  "active": true,
  "description": "Detects exposed AWS Access Key IDs and secret signatures."
}
```

### DashboardStats
```json
{
  "totalScans": 14,
  "openVulnerabilities": 8,
  "criticalExposures": 3,
  "resolvedSecrets": 12,
  "activeShields": 18
}
```

### SettingsData
```json
{
  "alertEmail": "alex.morgan@example.com",
  "frequency": "instant",
  "autoQuarantine": true,
  "engineOnline": true
}
```

---

## 6. Critical Security Requirements for the Backend

1. **Masked Secrets Only:** The backend scanner must NEVER send unmasked plaintext credentials to the client. Only `maskedValue` (e.g., `AKIA****************5X2A`) may be transmitted.
2. **Strict Server-Side Validation:**
   - Validate repository URLs: must match `^https://github\.com/[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$`
   - Reject local IP ranges, private intranet coordinates, and non-HTTPS URLs (SSRF prevention).
3. **OAuth `state` Verification:** The OAuth flow must generate a cryptographically strong, signed `state` parameter bound to the user's pre-session to prevent CSRF authentication attacks.
4. **Least-Privilege GitHub Scope:** Scope requested from GitHub must be strictly read-only (`read:user`, `user:email`, read metadata for public repos).
5. **CSRF Mitigation Header:** For all state-changing endpoints (`POST`, `PUT`, `PATCH`, `DELETE`), the frontend sends `X-Requested-With: SecretGuard`. The backend should verify this custom header or pair it with CSRF tokens.
6. **Session Expiry Handling:** When a session cookie expires or is revoked, the backend must respond with `401 Unauthorized` with JSON `{ "error": { "code": "SESSION_EXPIRED", "message": "Session expired." } }`.

---

## 7. Frontend Switch-Over Checklist

When connecting the real backend:
1. Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
2. Configure environment variables in `.env.local`:
   ```env
   VITE_API_BASE_URL=http://localhost:8080
   VITE_USE_MOCK=false
   ```
3. Restart the Vite development server:
   ```bash
   npm run dev
   ```
4. Verify the flow:
   - Visiting `/` redirects unauthenticated visitors to `/login`
   - "Continue with Google" redirects to `{VITE_API_BASE_URL}/auth/google`
   - "Continue with GitHub" redirects to `{VITE_API_BASE_URL}/auth/github`
   - Backend redirects back to `/auth/callback?status=success&returnTo=/dashboard`
   - Connected repositories load from `GET /github/repos`
