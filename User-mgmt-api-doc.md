# 📘 User Management API Documentation 
***

## **Overview**
The User Management API allows you to create, retrieve, update, and delete user accounts in your application. This documentation covers essential endpoints for user registration, authentication, profile updates, and account deletion. It also explains how to send payloads, use API keys for authorization, and test requests using tools like Postman.

API Base URL:
https://reqres.in/api

________________________________________
## 🔐 Authentication 
*  This API is free for public use.
*  For over 100 requests/day or when using Postman, an API key is required.

API Key:
x-api-key: reqres-free-v1

**NOTE**: Include this in the Headers tab in Postman.
________________________________________

## 🔧 Common Headers (for all endpoints)

Header Name|	Value |
---------------|--------|
Content-Type |	application/json|
x-api-key        |	reqres-free-v1|


📤 # 1. Create a New User
*  Endpoint: /users
*  Method: POST
*  Description: Creates a new user record.

## Request Payload (Body):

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
## Success Response:
![Image](https://github.com/user-attachments/assets/3fa74332-b210-4064-a8f9-f4af38321f1d)


#  🔁 2. Update an Existing User
*  Endpoint: /users/{id}
*  Method: PUT

## Request Payload(body):
```
{
  "name": "Jane Smith",
  "job": "Product Manager"
}
```
## Success Response: 

![Image](https://github.com/user-attachments/assets/679a31ce-cc06-4045-ab19-4eff39385393)

📥 # 3. Get a Single User
*  Endpoint: /users/{id}
*  Method: GET
```
Example:
curl -X GET https://reqres.in/api/users/2 
  -H "x-api-key: reqres-free-v1"
  -H "Content-Type: application/json"
```

## Success Response:

![Image](https://github.com/user-attachments/assets/edbdf3cb-a290-477d-8ad7-31992c8ca7d1)

# 4. Delete a User

*  Endpoint: /users/{id}
*  Method: DELETE
*  Description: Deletes the user with the specified ID.

## 📤 Example Response
Status Code: `204 No Content`









``