# 🌌 NASA Astronomy Picture of the Day (APOD) API Documentation

The **NASA APOD API** lets you retrieve images or videos of celestial events along with descriptions written by NASA astronomers.

---

## 🔑 Authentication

To access the API, an API key is required.

| Type       | Key        | Notes                                           |
|------------|------------|-------------------------------------------------|
| Demo Key   | DEMO_KEY   | Shared key with rate limits                     |
| Personal   | (register) | Get a free key at [api.nasa.gov](https://api.nasa.gov) |

Add it as a query parameter:
?api_key=YOUR_API_KEY



---

## 📍 Endpoint

| Purpose                  | URL                                           | Method |
|--------------------------|-----------------------------------------------|--------|
| Get daily APOD image     | `https://api.nasa.gov/planetary/apod`         | GET    |

---

## 📄 HTTP Method

GET
---

## 🧾 Query Parameters

| Name         | Type     | Required | Description                                                                 |
|--------------|----------|----------|-----------------------------------------------------------------------------|
| `api_key`    | string   | Yes      | Your API key                                                                |
| `date`       | string   | No       | Retrieve APOD for a specific date (YYYY-MM-DD)                              |
| `start_date` | string   | No       | Start of date range (used with `end_date`)                                  |
| `end_date`   | string   | No       | End of date range                                                           |
| `count`      | integer  | No       | Number of random results (max: 100)                                         |
| `thumbs`     | boolean  | No       | Return video thumbnails if media is a video                                 |
| `hd`         | boolean  | No       | Return high-definition version of the image if available                    |

---

## 📤 Example Requests

### 1. Get APOD for a specific date

GET https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&date=2025-05-24


### 2. Get a random APOD

GET https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&count=1


### 3. Get a date range

GET https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&start_date=2025-05-20&end_date=2025-05-24


---

## 📦 Response Structure

### 🔁 Single Item Response

| Field         | Type    | Description                                  |
|---------------|---------|----------------------------------------------|
| `date`        | string  | Date of the APOD image                        |
| `explanation` | string  | Description of the image                      |
| `hdurl`       | string  | High-resolution image URL (if available)     |
| `media_type`  | string  | `"image"` or `"video"`                       |
| `title`       | string  | Title of the APOD                             |
| `url`         | string  | Image or video URL                            |

**Example:**
```json
{
  "date": "2025-05-24",
  "explanation": "A beautiful galaxy captured by Hubble...",
  "hdurl": "https://apod.nasa.gov/apod/image/2305/example_hd.jpg",
  "media_type": "image",
  "title": "Andromeda Awakens",
  "url": "https://apod.nasa.gov/apod/image/2305/example.jpg"
}

🔁 Multiple Items Response (for count or date range)
Returns an array of APOD items.

[
  {
    "date": "2025-05-23",
    "title": "Eclipse Over Mountains",
    "media_type": "image",
    "url": "https://apod.nasa.gov/apod/image/eclipse.jpg",
    "explanation": "Explanation text..."
  },
  {
    "date": "2025-05-22",
    "title": "Hubble Sees New Star",
    "media_type": "image",
    "url": "https://apod.nasa.gov/apod/image/star.jpg",
    "explanation": "Explanation text..."
  }
]


### ❌ Error Messages

| HTTP Status | Error Code            | Description                                                                 |
|-------------|-----------------------|-----------------------------------------------------------------------------|
| 400         | INVALID_DATE          | The date or date range is invalid or out of supported range.               |
| 403         | API_KEY_INVALID       | The API key is missing or incorrect.                                       |
| 403         | RATE_LIMIT_EXCEEDED   | Exceeded the allowed number of requests per hour.                          |
| 500         | SERVER_ERROR          | Internal server error. Please try again later.   




Example Error:

{
  "error": {
    "code": "API_KEY_INVALID",
    "message": "An invalid api_key was supplied. Get one at https://api.nasa.gov"
  }
}


### 🚦 Rate Limits

| API Key Type | Requests per Hour | Notes                                                 |
|--------------|------------------|-------------------------------------------------------|
| DEMO_KEY     | 30               | Shared across all users. Not suitable for production. |
| Personal Key | 1000+            | Recommended. Get yours at [https://api.nasa.gov](https://api.nasa.gov). |

