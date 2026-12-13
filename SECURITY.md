# Security Policy

## Supported Versions

Use this section to tell people about which versions of your project are
currently being supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| 5.1.x   | :white_check_mark: |
| 5.0.x   | :x:                |
| 4.0.x   | :white_check_mark: |
| < 4.0   | :x:                |

## Reporting a Vulnerability
A high-level security policy for JSON Schema validation focuses on defense in depth across input validation, parsing constraints, and schema management.

Input Validation & Boundary Enforcement
Strict Schema Enforcement: Validate all incoming JSON payloads against predefined schemas at the API boundary before executing business logic. Set additionalProperties: false to reject unexpected fields, preventing mass assignment and prototype pollution attacks.
Data Constraints: Enforce strict data types, required fields, and length/value boundaries. Apply maxLength constraints on string fields prior to regex evaluation to prevent Regular Expression Denial of Service (ReDoS).

Parsing & Resource Exhaustion Controls
Payload Limits: Restrict maximum payload sizes (typically around 1 MB), limit maximum nesting depth (e.g., 10 levels), and cap array lengths and object key counts to prevent Denial of Service (DoS) via memory or CPU exhaustion.
Safe Parsing: Use native parsers like JSON.parse() instead of eval(). Implement timeout limits for validation operations and handle duplicate keys safely.

Schema Management & Resolution
Local Registry Resolution: Disable dynamic schema retrieval over HTTP or file systems by default. Resolve external references strictly against a local registry.
Identifier Collision Prevention: Reject schemas with $id values that collide with or shadow previously registered trusted schemas.
Cycle & Reference Limits: Detect and terminate infinite loops during reference resolution. Impose limits on dynamic reference resolution to avoid exponential schema growth.

Transport & HTTP Headers
Content-Type Enforcement: Strictly require Content-Type: application/json on mutating endpoints (POST, PUT, PATCH, DELETE) to trigger CORS preflights and block CSRF attacks.
Security Headers: Set response headers including X-Content-Type-Options: nosniff, Cache-Control: no-store, and maintain a strict CORS origin whitelist.

Use this section to tell people how to report a vulnerability.

Tell them where to go, how often they can expect to get an update on a
reported vulnerability, what to expect if the vulnerability is accepted or
declined, etc.
