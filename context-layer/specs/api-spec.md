---
hydration:
  asset: "api-spec"
  version: "1.0.0"
  updated: "2026-05-19"
  adr_ref: "ADR-001"
---

# API Constraints

> **Layer**: Context Layer · **Responsibility**: Runtime constraints for API contracts
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review
> **Relationship to project-spec.md**: project-spec §4 defines API design principles; this file defines concrete contract constraints

---

## 1. Route Definition Standards

### 1.1 Route Naming

| Rule | Constraint | Example |
|:-----|:-----|:-----|
| Path Format | kebab-case, all lowercase | `/api/v1/user-profile` |
| Version Prefix | Required; format `/api/v{N}/` | `/api/v1/`, `/api/v2/` |
| Resource Naming | Use plural nouns | `/api/v1/users` |
| Nested Resources | Maximum 2 levels | `/api/v1/users/{id}/orders` |
| Action Endpoints | Only for non-CRUD operations | `/api/v1/users/{id}/activate` |

### 1.2 HTTP Method Mapping

| Method | Purpose | Idempotent | Request Body | Response |
|:-----|:-----|:-------|:-------|:-----|
| GET | Query resources | Yes | None | 200 + resource |
| POST | Create resource / trigger action | No | Resource data | 201 + Location |
| PUT | Fully replace resource | Yes | Complete resource | 200 + resource |
| PATCH | Partially update resource | No | Partial fields | 200 + resource |
| DELETE | Delete resource | Yes | None | 204 No Content |

### 1.3 Route Registration Constraints

- All routes must be defined in the API spec before implementation
- Do not add undeclared routes during implementation
- Route changes are API contract changes and require the Decision Layer change process during a freeze

---

## 2. Request/Response Schemas

### 2.1 Request Schema Template

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["data"],
  "properties": {
    "data": {
      "type": "object",
      "description": "Request body data; fields are defined by the specific API"
    },
    "meta": {
      "type": "object",
      "properties": {
        "requestId": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 2.2 Response Schema Templates

#### Success Response

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["data", "meta"],
  "properties": {
    "data": {
      "type": "object",
      "description": "Response body data; structure is defined by the specific API"
    },
    "meta": {
      "type": "object",
      "required": ["requestId", "timestamp", "version"],
      "properties": {
        "requestId": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" },
        "version": { "type": "string", "pattern": "^v\\d+$" },
        "pagination": {
          "type": "object",
          "properties": {
            "page": { "type": "integer", "minimum": 1 },
            "pageSize": { "type": "integer", "minimum": 1, "maximum": 100 },
            "total": { "type": "integer", "minimum": 0 },
            "hasMore": { "type": "boolean" }
          }
        }
      }
    }
  }
}
```

#### Error Response

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["error"],
  "properties": {
    "error": {
      "type": "object",
      "required": ["code", "message"],
      "properties": {
        "code": { "type": "string", "description": "Machine-readable error code; see §3" },
        "message": { "type": "string", "description": "Human-readable error description" },
        "details": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "field": { "type": "string" },
              "issue": { "type": "string" },
              "suggestion": { "type": "string" }
            }
          }
        },
        "docUrl": { "type": "string", "format": "uri", "description": "Link to error documentation" }
      }
    },
    "meta": {
      "type": "object",
      "properties": {
        "requestId": { "type": "string", "format": "uuid" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    }
  }
}
```

### 2.3 Schema Constraint Rules

| Rule | Constraint | Rationale |
|:-----|:-----|:-----|
| Do not use the `any` type | All fields must have explicit types | Type safety |
| Must define required | Every schema must declare required fields | Prevent partial data |
| Strings must have length limits | `maxLength` / `minLength` | Prevent oversized input |
| Numbers must have range limits | `minimum` / `maximum` | Prevent out-of-range values |
| Enums must be exhaustive | Do not use open strings to represent finite options | Prevent invalid values |
| Nesting depth ≤ 4 | Schema nesting must not exceed 4 levels | Readability and performance |
| Do not allow `$ref` cycles | Schema references must not form cycles | Parsing safety |

---

## 3. Error Code Enumeration

### 3.1 Error Code Format

```
{DOMAIN}_{SEVERITY}{NUMBER}

DOMAIN:    Resource-domain abbreviation (3-5 letters)
SEVERITY:  E (Error) / W (Warning)
NUMBER:    3-digit number (001-999)
```

### 3.2 Common Error Codes

| Error Code | HTTP Status | Meaning | Trigger Condition |
|:-------|:----------|:-----|:---------|
| `GEN_E001` | 400 | Invalid request parameters | Request body does not conform to the schema |
| `GEN_E002` | 401 | Unauthenticated | Missing or invalid authentication credentials |
| `GEN_E003` | 403 | Forbidden | Authenticated but lacking permission for the operation |
| `GEN_E004` | 404 | Resource not found | No record corresponds to the requested resource ID |
| `GEN_E005` | 409 | Resource conflict | Unique constraint conflict during creation |
| `GEN_E006` | 422 | Semantic error | Parameter format is valid but semantics are invalid |
| `GEN_E007` | 429 | Too many requests | Rate limit exceeded |
| `GEN_E008` | 500 | Internal error | Unexpected server-side exception |
| `GEN_E009` | 503 | Service unavailable | Dependent service unreachable |

### 3.3 Domain-Specific Error Codes

Each domain must define its own error code prefix:

| Domain | Prefix | Example |
|:---|:-----|:-----|
| Context | `CTX_` | `CTX_E001` — Invalid spec file format |
| Orchestration | `ORC_` | `ORC_E001` — Invalid state transition |
| Execution | `EXE_` | `EXE_E001` — Test coverage below threshold |
| Skills | `SKL_` | `SKL_E001` — Skill loading failed |
| Tools | `TOL_` | `TOL_E001` — Tool execution timed out |

### 3.4 Error Code Management Rules

- Error codes cannot be reused once published (retired codes do not return their numbers)
- New error codes must be registered in the API spec
- Deprecated error codes must be marked `deprecated` and retained for at least 2 version cycles
- Error messages must not expose internal implementation details (stack traces, SQL, file paths)

---

## 4. Authentication and Authorization Standards

### 4.1 Authentication Methods

| Method | Use Case | Credential Location | Format |
|:-----|:---------|:---------|:-----|
| Bearer Token | API calls | `Authorization: Bearer {token}` | JWT |
| API Key | Service-to-service calls | `X-API-Key: {key}` | 32-character hex |
| No Authentication | Public read-only endpoints | — | — |

### 4.2 Authentication Constraints

- All write operations require authentication (POST/PUT/PATCH/DELETE)
- Read operations (GET) require authentication by default unless marked `public: true` in the route definition
- Do not pass credentials in the URL (`?token=xxx`)
- Do not log complete authentication credentials

### 4.3 Authorization Model

```
Role hierarchy:
  admin    → all operations
  editor   → read/write operations (excluding system configuration)
  viewer   → read-only operations

Permission checks:
  1. Authentication succeeds → check role
  2. Role matches → check resource permission
  3. Resource permission matches → allow operation
  4. Any step fails → return GEN_E003
```

### 4.4 Token Lifecycle

| Parameter | Value | Description |
|:-----|:---|:-----|
| Access Token Lifetime | 15 minutes | Short-lived credential |
| Refresh Token Lifetime | 7 days | Long-lived credential, used only for refresh |
| Token Signing Algorithm | RS256 | Asymmetric signing |
| Token Refresh Window | Last 5 minutes of the validity period | Avoid concurrent refreshes |

---

## 5. Versioning Strategy

### 5.1 Versioning Rules

| Change Type | Version Action | Example |
|:---------|:---------|:-----|
| Add optional field | MINOR (no API version bump) | Add `meta.debugInfo` to the response |
| Add endpoint | MINOR | Add `/api/v1/reports` |
| Remove field | MAJOR (API version bump) | Remove `legacyId` in `/api/v2/` |
| Change field type | MAJOR | `id: string` → `id: number` |
| Change semantics (no structural change) | MAJOR | Change sort direction from ASC to DESC |

### 5.2 Compatibility Guarantees

- Must remain backward compatible within the same MAJOR version
- Deprecated endpoints must be marked `deprecated: true` and include a `Sunset` response header
- Deprecated endpoints must be retained for at least 2 MAJOR version cycles
- Migration guides must be recorded as part of an ADR

### 5.3 Version Negotiation

| Method | Priority | Example |
|:-----|:-------|:-----|
| URL path prefix | 1 (highest) | `/api/v1/users` |
| Accept Header | 2 | `Accept: application/vnd.api+json; version=1` |
| Custom Header | 3 | `X-API-Version: 1` |

When multiple methods conflict in the same request, use the highest priority.

---

## 6. Rate Limiting

### 6.1 Limit Rules

| Endpoint Type | Limit | Window |
|:---------|:-----|:-----|
| Read operations | 100 requests | per minute |
| Write operations | 30 requests | per minute |
| Batch operations | 10 requests | per minute |
| Authentication endpoints | 5 requests | per minute |

### 6.2 Rate Limit Response

When the limit is exceeded, return `GEN_E007` (429) with the following response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1716123456
Retry-After: 30
```

---

## 7. Prohibited Patterns

### API Design Prohibitions

- Do not pass parameters in a request body for GET requests
- Do not return a bare array as the top-level response (it must be wrapped in an object)
- Do not use verbs as resource names (`/getUsers` → `/users`)
- Do not expose internal IDs (database auto-increment IDs, etc.) in responses
- Do not provide unpaginated list endpoints

### Security Prohibitions

- Do not expose stack traces in error responses
- Do not pass sensitive parameters in the URL
- Do not pass authentication credentials cross-origin (unless CORS is explicitly configured)
- Do not transmit authentication information in plaintext

---

## 8. Project Adaptation Guide

> The constraints in this file are based on general RESTful API best practices. When using gs-hybrid-v3 to govern other projects, adapt it according to the following process.

### Adaptation Process

1. **Copy this file** as the project-specific `api-spec.md`
2. **Replace the following sections** to match the target project:
   - §1 Route Definition — replace with the project's route table
   - §3 Error Codes — replace with the project's error code system
   - §4 Authentication and Authorization — replace with the project's authentication scheme (e.g., OAuth2, API Key)
   - §5 Versioning — replace with the project's versioning strategy (e.g., gRPC does not use URL prefixes)
   - §6 Rate Limiting — replace with the project's rate-limit configuration
3. **Retain §2 Schema Constraints and §7 Prohibited Patterns** — these are general constraints
4. **Confirm the adapted spec through Decision Layer review**

### General Constraints That Must Be Retained

Regardless of project differences, the following constraints must not be removed:
- All fields must have explicit types (no `any`)
- Error responses must contain `code` + `message`
- Write operations must require authentication
- A versioning strategy must be defined
- Error responses must not expose internal implementation details

---

## 9. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-19 | Initial creation | AI | ADR-001 |

---

**Related Files**: [project-spec](./project-spec.md) · [architecture-spec](./architecture-spec.md) · [constraints-spec](./constraints-spec.md) · [domain-boundaries](./domain-boundaries.md)
