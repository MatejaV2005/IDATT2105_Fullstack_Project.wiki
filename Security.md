# Security
 
## Overview
 
The application implements a layered security architecture combining stateless JWT authentication, role-based access control, tenant isolation, and centralized error handling. Security is enforced at multiple levels: the HTTP filter chain, method-level annotations, and the service layer.
 
---
 
## Authentication
 
### JWT Access Token
 
All authenticated API requests require a JWT access token in the `Authorization: Bearer <token>` header. The token is signed using HMAC-SHA256 and contains the following claims:
 
| Claim | Description |
|-------|-------------|
| `sub` | User ID |
| `email` | User's email address |
| `legalName` | User's legal name |
| `role` | Role within the selected organization (OWNER, MANAGER, or WORKER) |
| `orgId` | Organization ID the token is scoped to (null if user has no organization) |
 
The access token expires after **15 minutes**. This short lifespan limits the damage window if a token is intercepted — even in the absence of a token blacklist, the exposure is bounded. The stateless design means the backend never stores access tokens or maintains session state.
 
### Refresh Token
 
Session continuity is maintained through a refresh token stored as an **HttpOnly cookie**. The refresh token has a 7-day lifespan and is stored as a BCrypt hash in the database — the raw token is never persisted.
 
When the access token expires, the frontend's Axios interceptor automatically calls `/auth/refresh`, which validates the refresh token, rotates it (issues a new one and invalidates the old), and returns a fresh access token. This rotation-on-use pattern means a stolen refresh token can only be used once before it becomes invalid.
 
**Cookie attributes:**
 
| Attribute | Value | Purpose |
|-----------|-------|---------|
| HttpOnly | true | Prevents JavaScript access, mitigating XSS token theft |
| SameSite | Strict | Cookie only sent on same-site requests, mitigating CSRF |
| Path | /api/auth | Cookie scoped to auth endpoints only, not sent on every API call |
 
**Note on the Secure flag:** The application currently runs over HTTP in the development environment, so the `Secure` flag is not enabled. In a production deployment, HTTPS would be configured on the Nginx reverse proxy (via TLS certificates), and the `Secure` flag would be enabled to ensure the cookie is only transmitted over encrypted connections. This is a conscious environment-specific decision — the cookie security model is designed for production HTTPS, with the flag disabled only to support local development over HTTP.
 
---
 
## JwtAuthFilter
 
The `JwtAuthFilter` is a `OncePerRequestFilter` that sits in Spring Security's filter chain and processes every incoming request. Its behavior is deliberately non-intrusive:
 
1. Checks for an `Authorization` header with the `Bearer` prefix
2. If absent or malformed — the filter does nothing and the request continues unauthenticated. Spring Security's default behavior returns 401 if the endpoint requires authentication
3. If present — extracts claims from the token, constructs a `JwtUserPrinciple` record (userId, orgId, email, role), and stores it in the `SecurityContext`
 
The filter never throws exceptions on invalid tokens. It simply skips setting the `SecurityContext`, which lets Spring Security handle the 401 response naturally. This avoids leaking information about why authentication failed at the filter level.
 
---
 
## SecurityConfig
 
The Spring Security filter chain is configured with minimal rules at the HTTP level, delegating authorization decisions to method-level annotations on individual controllers.
 
**Key configuration decisions:**
 
**Stateless sessions** — `SessionCreationPolicy.STATELESS` ensures the server never creates an HTTP session. All state lives in the JWT, making the backend horizontally scalable and eliminating session fixation attacks.
 
**CSRF disabled** — Cross-Site Request Forgery protection is disabled because the application uses JWT in the `Authorization` header for API authentication, not cookie-based session authentication. CSRF attacks exploit the browser's automatic cookie attachment — since the access token is stored in memory and attached manually by the frontend, CSRF is not a viable attack vector.
 
**Public endpoints** — Only `/api/auth/login`, `/api/auth/register`, and `/api/auth/refresh` are accessible without a valid token. All other endpoints fall under the catch-all `anyRequest().authenticated()` rule.
 
**CORS** — Cross-Origin Resource Sharing is handled at the Nginx reverse proxy level. Since the frontend and backend are served from the same origin through Nginx, cross-origin restrictions do not apply in the standard deployment configuration.
 
---
 
## Authorization
 
### @PreAuthorize
 
Authorization is enforced at the controller method level using Spring Security's `@PreAuthorize` annotations, enabled via `@EnableMethodSecurity` on the security configuration. This approach was chosen over URL-based `requestMatchers` because endpoints are organized by resource (courses, certificates, organizations), not by role. A single resource path like `/courses` requires different access levels per HTTP method — GET is open to all authenticated users, while POST is restricted to OWNER and MANAGER.
 
**Patterns in use:**
 
| Expression | Usage |
|------------|-------|
| `@PreAuthorize("isAuthenticated()")` | Any user with a valid JWT — viewing courses, own certificates, own profile |
| `@PreAuthorize("hasAnyAuthority('OWNER', 'MANAGER')")` | Administrative operations — creating courses, managing certificates, updating organization settings |
 
The role claim from the JWT is registered as a Spring Security granted authority by the `JwtAuthFilter`, which enables these expressions to evaluate correctly.
 
### Tenant Isolation
 
Every data operation is scoped to the caller's organization. This is enforced in the service layer through a consistent pattern:
 
1. Extract `orgId` and `userId` from the `JwtUserPrinciple`
2. Query `org_user_bridge` to verify the user is a member of the organization
3. If membership is not found, return **404** (not 403) — this avoids leaking the existence of organizations the user is not part of
4. All subsequent database queries filter by `orgId`
 
This ensures complete data isolation between organizations. A user in Organization A cannot access, modify, or even confirm the existence of data belonging to Organization B, regardless of their role.
 
---
 
## Password Security
 
Passwords are hashed using **BCrypt** via Spring Security's `BCryptPasswordEncoder`. BCrypt generates a unique salt per password and embeds it within the hash string, so no separate salt column is needed in the database. The `password_data` column stores the complete BCrypt output.
 
BCrypt's work factor makes brute-force attacks computationally expensive — each password comparison is intentionally slow, which is a feature, not a bug, for authentication endpoints.
 
---
 
## Error Handling and Information Leakage
 
The application uses a `GlobalExceptionHandler` annotated with `@RestControllerAdvice` to provide centralized, consistent error responses across the API. This handler intercepts common exception types and maps them to appropriate HTTP status codes with clean JSON responses:
 
| Exception | HTTP Status | Purpose |
|-----------|-------------|---------|
| `MethodArgumentNotValidException` | 400 | DTO validation failures (field-level error messages) |
| `IllegalArgumentException` | 400 | Business rule violations |
| `BadCredentialsException` | 401 | Authentication failures |
| `AccessDeniedException` | 403 | Insufficient role/permissions |
| `EntityNotFoundException` | 404 | Resource not found or not in tenant scope |
| `DataIntegrityViolationException` | 409 | Duplicate entries or referential integrity violations |
 
For certain endpoints where additional context-specific error handling is required, controllers supplement the global handler with localized try-catch blocks. This is a deliberate design choice — the `GlobalExceptionHandler` provides a consistent baseline for all standard exception types, while controllers retain the flexibility to handle edge cases with more specific responses where the global mapping alone would not convey sufficient context. Both mechanisms produce the same JSON error format (`{"error": "message"}`), ensuring the frontend receives a uniform response structure regardless of which layer handles the exception.
 
No stack traces or internal class names are exposed in error responses. Exception messages are written to be informative for the client without revealing implementation details.
 
---
 
## OWASP Alignment
 
The following table maps the application's security measures to relevant OWASP Top 10 threats:
 
| Threat | Mitigation |
|--------|------------|
| **Broken Access Control** | Role-based `@PreAuthorize` on every endpoint, tenant isolation via `org_user_bridge` verification in the service layer |
| **Cryptographic Failures** | BCrypt for password hashing with embedded salt, HMAC-SHA256 for JWT signing, refresh tokens stored as hashes |
| **Injection** | JPA parameterized queries throughout — no string concatenation in database operations |
| **Insecure Design** | Separation of concerns between authentication (filter), authorization (annotations), and tenant scoping (service layer) |
| **Security Misconfiguration** | Spring Security filter chain on all endpoints, no default credentials, error responses do not leak internal details |
| **Vulnerable Components** | Dependencies managed through Maven with Spring Boot starter versions |
| **Authentication Failures** | Short-lived access tokens (15 min), refresh token rotation, BCrypt cost factor, consistent error messages that do not distinguish between "user not found" and "wrong password" |
| **Data Integrity Failures** | JWT signature verification on every request, refresh token hash comparison prevents tampering |
| **Logging and Monitoring** | SLF4J logging on all authentication events (login attempts, failures, token refresh, logout) with structured messages |
 
**HTTPS consideration:** The application currently operates over HTTP for local development. In a production environment, HTTPS would be configured at the Nginx reverse proxy layer, and the refresh token cookie's `Secure` flag would be enabled. All other cookie security attributes (HttpOnly, SameSite Strict, scoped Path) are active regardless of the transport protocol.