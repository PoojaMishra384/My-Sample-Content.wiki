# 🌌 NASA Astronomy Picture of the Day (APOD) API Documentation

This API provides access to NASA's Astronomy Picture of the Day (APOD), featuring a daily image or video along with a brief explanation written by a professional astronomer.

## 🔑 API Key

To use the APOD API, you'll need a free API key.

**How to get your API key:**

1. Visit the [NASA API Portal](https://api.nasa.gov/)
2. Fill out the registration form
3. You'll receive your API key by email

> ✅ For testing, you can use the demo key: `DEMO_KEY` (but it has usage limits)

---

## 📥 Endpoint

**Base URL:**

https://api.nasa.gov/planetary/apod


---

## 📄 HTTP Method


---

## 🧾 Query Parameters

| Parameter  | Type    | Required | Description                                                  |
|------------|---------|----------|--------------------------------------------------------------|
| `api_key`  | string  | Yes      | Your NASA API key                                            |
| `date`     | string  | No       | The date of the APOD image (format: YYYY-MM-DD)             |
| `hd`       | boolean | No       | Set to `true` to get high-resolution image                  |
| `count`    | integer | No       | Get `n` random images (max 100)                             |
| `thumbs`   | boolean | No       | Return video thumbnails (if media is a video)               |

---

## 🧪 Example Requests

**Get APOD for a specific date:**

GET https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&date=2025-05-24

**Get a random APOD:**

GET https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&count=1


> Replace `YOUR_API_KEY` with your actual API key

---

## 📤 Example Response (JSON)

```json
{
  "date": "2025-05-24",
  "explanation": "A brief description of the image or video.",
  "hdurl": "https://apod.nasa.gov/apod/image/2305/example_hd.jpg",
  "media_type": "image",
  "service_version": "v1",
  "title": "Astronomy Picture Title",
  "url": "https://apod.nasa.gov/apod/image/2305/example.jpg"
}


##  Error Response Example
{
  "error": {
    "code": "API_KEY_INVALID",
    "message": "An invalid api_key was supplied. Get one at https://api.nasa.gov"
  }
}

