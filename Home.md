# 📘 API Documentation

---

## 🔹 API Overview
- **API Name**: [Your API Name]
- **Version**: v1
- **Base URL**: `https://api.example.com/v1`
- **Description**: A brief summary of what your API does.
- **Authentication**: Bearer Token / OAuth2 / API Key
- **Format**: JSON
- **Rate Limits**: 1000 requests per hour

---

## 🔹 Authentication

### ✅ Method: Bearer Token

Authorization: Bearer {access_token}

- **How to Get Token**: [Explain OAuth flow or API key generation]
- **Token Expiry**: 1 hour
- **Scopes (if applicable)**: `read`, `write`, `admin`

---

## 🔹 Endpoint: `GET /users`

### ✅ Get a list of all users

| Field        | Description                        |
|--------------|------------------------------------|
| **Method**   | `GET`                              |
| **URL**      | `/users`                           |
| **Auth**     | Required                           |
| **Response** | 200 OK (JSON)                      |

### 🔸 Request Example

```bash
curl -X GET "https://api.example.com/v1/users" \
-H "Authorization: Bearer YOUR_TOKEN"

---

🔸 Query Parameters

| Name  | Type | Required | Description          |
|-------|------|----------|----------------------|
| **page**  | int  | No       | Page number          |
| **limit** | int  | No       | No of items per page |

---
```
🔸 Response Example (200 OK)
{
  "data": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 100
  }
}
```

---

🔸 Error Responses

| Status Code     | Error Message                        | Description |
|--------------|------------------------------------|--------------|
| **401**   | `unauthorised`                              |Missing or invalid token|
| **403**      | `Forbidden`                           | User doesnot have permission|
| **500**     | `Internal Server Error`                         | Unexpected failure on server |

---

🔹 Endpoint: POST /users
✅ Create a new user

| Field        | Description                        |
|--------------|------------------------------------|
| **Method**   | `Post`                              |
| **URL**      | `/users`                           |
| **Auth**     | Required                           |
| **Response** | 201 Created (JSON)                      |
|Payload | JSON|

---

🔸 Request Body

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "SecurePass123!"
}

---

🔸 Request Body Parameters

<html>
<body>
<!--StartFragment--><h3 data-start="2671" data-end="2701">🔸 Request Body Parameters</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Field | Type | Required | Description
-- | -- | -- | --
name | string | Yes | Full name of the user
email | string | Yes | Valid email address
password | string | Yes | Minimum 8 characters

</div></div><!--EndFragment-->
</body>
</html>

---

🔸 Response Example (201 Created)

{
  "id": 2,
  "name": "Jane Doe",
  "email": "jane@example.com",
  "created_at": "2025-05-26T10:23:00Z"
}

---
<html>
<body>
<!--StartFragment--><h3 data-start="2671" data-end="2701">🔸 Request Body Parameters</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Field | Type | Required | Description
-- | -- | -- | --
name | string | Yes | Full name of the user
email | string | Yes | Valid email address
password | string | Yes | Minimum 8 characters

</div></div><!--EndFragment-->
</body>
</html>

🔹 Pagination, Filtering & Sorting
Use ?page=2&limit=10 for pagination.

Use ?sort=name or ? filter[status]=active for sorting and filtering.

---

🔹 SDKs & Tools
[Link to Postman Collection]

[Link to JavaScript SDK]

[Link to Python SDK]

---

🔹 Support
Contact: support@example.com

Docs: [https://docs.example.com]

Status Page: [https://status.example.com]

