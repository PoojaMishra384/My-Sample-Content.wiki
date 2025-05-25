# 🌦️ OpenWeatherMap API Documentation - Current Weather Data

The **OpenWeatherMap API** provides current weather data for any location worldwide. You can fetch temperature, humidity, weather conditions, wind speed, and more.

---

## 🔑 Authentication

You must sign up to get your **API key** at: [https://openweathermap.org/api](https://openweathermap.org/api)

Pass the API key as a query parameter:

?appid=YOUR_API_KEY


---

## 📍 Endpoint

| Purpose               | URL                                          | Method |
|-----------------------|----------------------------------------------|--------|
| Current Weather Data  | `https://api.openweathermap.org/data/2.5/weather` | GET    |

---

## 📄 HTTP Method
GET

---

## 🧾 Query Parameters

| Name      | Type    | Required | Description                                                                 |
|-----------|---------|----------|-----------------------------------------------------------------------------|
| `q`       | string  | No       | City name (e.g., `q=London`)                                                |
| `lat`     | float   | No       | Latitude (use with `lon`)                                                  |
| `lon`     | float   | No       | Longitude (use with `lat`)                                                 |
| `appid`   | string  | Yes      | Your API key                                                               |
| `units`   | string  | No       | Units of measurement: `standard`, `metric`, or `imperial` (default: `standard`) |
| `lang`    | string  | No       | Language for response data (e.g., `lang=fr` for French)                    |

---

## 📤 Example Requests

### 1. Get current weather by city name

GET https://api.openweathermap.org/data/2.5/weather?q=Delhi&appid=YOUR_API_KEY&units=metric

### 2. Get weather by geographic coordinates

GET https://api.openweathermap.org/data/2.5/weather?lat=28.6139&lon=77.2090&appid=YOUR_API_KEY

---

## 📦 Response Structure

```json
{
  "coord": { "lon": 77.209, "lat": 28.6139 },
  "weather": [
    {
      "id": 721,
      "main": "Haze",
      "description": "haze",
      "icon": "50d"
    }
  ],
  "main": {
    "temp": 32.0,
    "feels_like": 33.1,
    "pressure": 1013,
    "humidity": 45
  },
  "wind": {
    "speed": 2.06,
    "deg": 70
  },
  "name": "Delhi"
}

---

### ❌ Error Messages

| HTTP Status | Error Code             | Description                                               |
|-------------|------------------------|-----------------------------------------------------------|
| `401`         | Invalid API key        | The API key is missing, incorrect, or expired.            |
| `404`         | City not found         | The requested location could not be found.                |
| `429`         | Too many requests      | You have exceeded the rate limit for your subscription.   |
| `500`         | Internal server error  | A temporary problem occurred on the server.               |

---

### 🚦 Rate Limits

| Plan         | Requests per Minute | Notes                                           |
|--------------|---------------------|-------------------------------------------------|
| `Free`         | 60                  | Best for development, testing, and small apps.  |
| `Startup`      | 600                 | Requires a paid subscription.                  |
| `Professional` | 3000+               | High-throughput access, depends on pricing tier.|

---
