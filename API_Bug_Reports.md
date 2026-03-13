# API Bug Reports

API: ReqRes Public API

---

## API_BUG_001

Title:
Login API returns generic error message when password is missing

Endpoint:
POST /api/login

Steps to Reproduce:
1. Send POST request to https://reqres.in/api/login
2. Provide email but omit password

Expected Result:
API should return clear validation message indicating missing password.

Actual Result:
API returns generic error message.

Severity:
Medium

Priority:
Medium

Status:
Open

---

## API_BUG_002

Title:
API error responses lack detailed validation messages

Endpoint:
Multiple endpoints

Steps to Reproduce:
1. Send invalid API requests
2. Observe error responses

Expected Result:
API should provide descriptive validation messages.

Actual Result:
Error responses are generic.

Severity:
Low

Priority:
Low

Status:
Open
