# Authentication API Negative Test Scenarios

## API-AUTH-NEG-001

Request without authentication token.

Expected:

401 Unauthorized

---

## API-AUTH-NEG-002

Request using an invalid token.

Expected:

401 Unauthorized

---

## API-AUTH-NEG-003

Request using an expired token.

Expected:

401 Unauthorized

---

## API-AUTH-NEG-004

Request using malformed Authorization header.

Expected:

Request should be rejected safely.

---

## API-AUTH-NEG-005

Authenticated user attempts to access a restricted resource.

Expected:

403 Forbidden

---

## API-AUTH-NEG-006

Send unexpected input in authentication-related parameters.

Expected:

Application should validate input and return a controlled 4xx response.

---

## Validation Checklist

- Status code
- Error message
- Sensitive data exposure
- Response schema
- Authorization behaviour
- Server stability