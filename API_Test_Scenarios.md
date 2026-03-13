# API Test Scenarios

API Under Test: ReqRes API  
Base URL: https://reqres.in

---

## GET User API

1. Verify GET user request returns status code 200 for valid user ID
2. Verify API returns correct user information
3. Verify API returns status code 404 for non-existing user

---

## GET List Users API

4. Verify API returns list of users
5. Verify API response includes pagination data
6. Verify response structure contains expected fields

---

## Create User API

7. Verify user can be created using POST request
8. Verify response returns created user data
9. Verify status code for successful creation

---

## Login API

10. Verify login API works with valid credentials
11. Verify login API returns authentication token
12. Verify login API fails when password is missing

---

## Error Handling

13. Verify API returns appropriate error message for invalid request
14. Verify API response codes follow REST standards
