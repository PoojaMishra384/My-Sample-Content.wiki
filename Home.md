📘 User Management API Documentation (for Portfolio Demo)
API Base URL:
https://reqres.in/api
This API allows you to test creating, updating, retrieving, and deleting user data with fake but realistic responses.
________________________________________
🔐 Authentication (Updated)
*  This API is free for public use.
*  For over 100 requests/day or when using Postman, an API key is now required.
API Key:
x-api-key: reqres-free-v1
**NOTE**Include this in the Headers tab in Postman.
________________________________________
🔧 Common Headers (for all endpoints)

Header Name|	Value |
---------------|--------|
Content-Type |	application/json|
x-api-key        |	reqres-free-v1|


📤 1. Create a New User
*  Endpoint: /users
*  Method: POST
*  Description: Creates a new user record.

Request Payload (Body):

```
{
  "name": "John Doe",
  "job": "Software Developer"
}

```

```
Sample cURL:
curl -X POST https://reqres.in/api/users \
  -H "Content-Type: application/json" \
  -H "x-api-key: reqres-free-v1" \
  -d '{"name": "John Doe", "job": "Software Developer"}'

```
Success Response 
![Image](https://github.com/user-attachments/assets/3fa74332-b210-4064-a8f9-f4af38321f1d)


🔁 2. Update an Existing User
*  Endpoint: /users/{id}
*  Method: PUT
Request Payload:
```
{
  "name": "Jane Smith",
  "job": "Product Manager"
}
```
Success Response 

![Image](https://github.com/user-attachments/assets/679a31ce-cc06-4045-ab19-4eff39385393)

📥 4. Get a Single User
*  Endpoint: /users/{id}
*  Method: GET
```
Example:
curl -X GET https://reqres.in/api/users/2 
  -H "x-api-key: reqres-free-v1"
```
Success Response:

![Image](https://github.com/user-attachments/assets/6ddc67cd-e14d-451c-8e92-390aefa11ad9)









