# API Test Cases

API: ReqRes Public API  
Base URL: https://reqres.in

---

## Module: GET User API

### TC_API_001 – Verify GET user by ID

Endpoint:
GET /api/users/2

Steps:
1. Send GET request to https://reqres.in/api/users/2

Expected Result:
Status code should be 200 and response should contain user details.


### TC_API_002 – Verify GET user with invalid ID

Endpoint:
GET /api/users/23

Steps:
1. Send GET request to https://reqres.in/api/users/23

Expected Result:
Status code should be 404 and response should indicate user not found.

---

## Module: List Users

### TC_API_003 – Verify GET list users

Endpoint:
GET /api/users?page=2

Steps:
1. Send GET request to https://reqres.in/api/users?page=2

Expected Result:
Status code should be 200 and response should contain list of users.

---

## Module: Create User

### TC_API_004 – Verify user creation

Endpoint:
POST /api/users

Request Body:

{
"name": "John",
"job": "QA Tester"
}

Steps:
1. Send POST request to https://reqres.in/api/users
2. Add JSON request body

Expected Result:
Status code should be 201 and response should contain created user details.

---

## Module: Login API

### TC_API_005 – Verify login with valid credentials

Endpoint:
POST /api/login

Request Body:

{
"email": "eve.holt@reqres.in",
"password": "cityslicka"
}

Expected Result:
Status code should be 200 and response should contain authentication token.

---

### TC_API_006 – Verify login with missing password

Endpoint:
POST /api/login

Request Body:

{
"email": "peter@klaven"
}

Expected Result:
Status code should be 400 and response should contain error message.
