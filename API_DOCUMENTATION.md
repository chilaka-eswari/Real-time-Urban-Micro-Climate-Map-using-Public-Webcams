# API Documentation

## Base URL
```
http://localhost:8000
```

## Authentication
Currently, no authentication is required. Future versions may implement API key authentication.

---

## Endpoints

### 1. Health Check

**GET** `/`

Returns API information and available endpoints.

**Response:**
```json
{
  "message": "Urban Micro-Climate API",
  "version": "1.0.0",
  "endpoints": {
    "webcams": "/api/webcams",
    "readings": "/api/readings",
    "comfort_map": "/api/comfort-map",
    "zones": "/api/zones",
    "websocket": "/ws"
  }
}
```

---

### 2. Webcam Management

#### List All Webcams

**GET** `/api/webcams`

Returns all registered webcam sources.

**Response:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Downtown View",
    "url": "https://example.com/webcam.jpg",
    "latitude": 40.7589,
    "longitude": -73.9851,
    "city": "New York",
    "country": "USA",
    "status": "active",
    "last_checked": "2025-10-04T10:30:00Z",
    "created_at": "2025-10-04T08:00:00Z"
  }
]
```

#### Get Specific Webcam

**GET** `/api/webcams/{webcam_id}`

Returns details for a specific webcam.

**Parameters:**
- `webcam_id` (path) - UUID of the webcam

**Response:** Single webcam object (same format as list item above)

**Error Responses:**
- `404` - Webcam not found

#### Create Webcam

**POST** `/api/webcams`

Register a new webcam source.

**Request Body:**
```json
{
  "name": "Central Park North",
  "url": "https://example.com/park.jpg",
  "latitude": 40.7829,
  "longitude": -73.9654,
  "city": "New York",
  "country": "USA"
}
```

**Response:** Created webcam object with generated ID

#### Delete Webcam

**DELETE** `/api/webcams/{webcam_id}`

Remove a webcam from the system.

**Parameters:**
- `webcam_id` (path) - UUID of the webcam

**Response:**
```json
{
  "message": "Webcam deleted successfully"
}
```

**Error Responses:**
- `404` - Webcam not found

---

### 3. Readings

#### Get All Latest Readings

**GET** `/api/readings`

Returns the most recent micro-climate reading from each webcam.

**Response:**
```json
[
  {
    "id": "650e8400-e29b-41d4-a716-446655440000",
    "webcam_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2025-10-04T10:30:00Z",
    "sun_exposure": 75.5,
    "brightness": 180.2,
    "cloud_cover": 35.0,
    "wind_indicator": 25.3,
    "wetness_score": 10.5,
    "visibility": 85.0,
    "comfort_index": 72.8,
    "image_url": null,
    "raw_analysis": {
      "image_shape": [1080, 1920, 3],
      "mean_rgb": [145.2, 152.3, 148.1],
      "std_rgb": [45.2, 38.7, 42.1]
    },
    "created_at": "2025-10-04T10:30:00Z"
  }
]
```

#### Get Reading for Specific Webcam

**GET** `/api/readings/{webcam_id}`

Returns the latest reading for a specific webcam.

**Parameters:**
- `webcam_id` (path) - UUID of the webcam

**Response:** Single reading object (same format as list item above)

**Error Responses:**
- `404` - No reading found for this webcam

---

### 4. Comfort Map

#### Get Comfort Map Data

**GET** `/api/comfort-map`

Returns all current comfort data points for map visualization.

**Response:**
```json
[
  {
    "latitude": 40.7589,
    "longitude": -73.9851,
    "comfort_index": 72.8,
    "sun_exposure": 75.5,
    "wind_indicator": 25.3,
    "wetness_score": 10.5,
    "timestamp": "2025-10-04T10:30:00Z",
    "webcam_name": "Downtown View"
  }
]
```

---

### 5. Zone Aggregation

#### Get Aggregated Zones

**GET** `/api/zones`

Returns aggregated micro-climate data for geographical zones.

**Query Parameters:**
- `min_lat` (required) - Minimum latitude
- `max_lat` (required) - Maximum latitude
- `min_lon` (required) - Minimum longitude
- `max_lon` (required) - Maximum longitude
- `grid_size_km` (optional) - Zone grid size in kilometers (default: 2.0)

**Example:**
```
GET /api/zones?min_lat=40.7&max_lat=40.8&min_lon=-74.0&max_lon=-73.9&grid_size_km=2.0
```

**Response:**
```json
[
  {
    "id": "750e8400-e29b-41d4-a716-446655440000",
    "zone_name": "Zone_0",
    "center_latitude": 40.75,
    "center_longitude": -73.95,
    "radius_meters": 1000.0,
    "avg_sun_exposure": 72.3,
    "avg_comfort_index": 68.5,
    "avg_wind_indicator": 28.7,
    "avg_wetness_score": 15.2,
    "webcam_count": 3,
    "last_updated": "2025-10-04T10:30:00Z",
    "created_at": "2025-10-04T10:30:00Z"
  }
]
```

---

### 6. Interpolation

#### Interpolate Comfort Index

**GET** `/api/interpolate`

Interpolates comfort index for any location based on nearby webcams.

**Query Parameters:**
- `lat` (required) - Target latitude
- `lon` (required) - Target longitude
- `radius` (optional) - Search radius in meters (default: 5000)

**Example:**
```
GET /api/interpolate?lat=40.7589&lon=-73.9851&radius=5000
```

**Response:**
```json
{
  "latitude": 40.7589,
  "longitude": -73.9851,
  "comfort_index": 71.2,
  "radius_meters": 5000
}
```

---

### 7. Operations

#### Trigger Manual Update

**POST** `/api/trigger-update`

Forces an immediate update of all webcams (bypasses scheduled interval).

**Response:**
```json
{
  "message": "Update triggered successfully",
  "readings_count": 4
}
```

---

## WebSocket

### Connect to Real-Time Updates

**WS** `/ws`

Establishes a WebSocket connection for real-time micro-climate updates.

**Connection:**
```javascript
const ws = new WebSocket('ws://localhost:8000/ws');

ws.onopen = () => {
  console.log('Connected');
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```

**Message Types:**

#### Initial Data
Sent immediately upon connection:
```json
{
  "type": "initial",
  "data": [
    {
      "latitude": 40.7589,
      "longitude": -73.9851,
      "comfort_index": 72.8,
      "sun_exposure": 75.5,
      "wind_indicator": 25.3,
      "wetness_score": 10.5,
      "timestamp": "2025-10-04T10:30:00Z",
      "webcam_name": "Downtown View"
    }
  ],
  "timestamp": "2025-10-04T10:30:00Z"
}
```

#### Updates
Sent every 5 minutes (configurable) with new readings:
```json
{
  "type": "update",
  "data": [...],
  "timestamp": "2025-10-04T10:35:00Z"
}
```

---

## Data Models

### WebcamSource
```typescript
{
  id: string (UUID)
  name: string
  url: string
  latitude: number
  longitude: number
  city: string
  country: string
  status: "active" | "inactive" | "error"
  last_checked: string (ISO 8601) | null
  created_at: string (ISO 8601)
}
```

### MicroClimateReading
```typescript
{
  id: string (UUID)
  webcam_id: string (UUID)
  timestamp: string (ISO 8601)
  sun_exposure: number (0-100)
  brightness: number (0-255)
  cloud_cover: number (0-100)
  wind_indicator: number (0-100)
  wetness_score: number (0-100)
  visibility: number (0-100)
  comfort_index: number (0-100)
  image_url: string | null
  raw_analysis: object | null
  created_at: string (ISO 8601)
}
```

### ComfortMapPoint
```typescript
{
  latitude: number
  longitude: number
  comfort_index: number (0-100)
  sun_exposure: number (0-100)
  wind_indicator: number (0-100)
  wetness_score: number (0-100)
  timestamp: string (ISO 8601)
  webcam_name: string
}
```

### AggregatedZone
```typescript
{
  id: string (UUID)
  zone_name: string
  center_latitude: number
  center_longitude: number
  radius_meters: number
  avg_sun_exposure: number (0-100)
  avg_comfort_index: number (0-100)
  avg_wind_indicator: number (0-100)
  avg_wetness_score: number (0-100)
  webcam_count: number
  last_updated: string (ISO 8601)
  created_at: string (ISO 8601)
}
```

---

## Error Handling

All endpoints follow standard HTTP status codes:

- `200 OK` - Successful request
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation error
- `500 Internal Server Error` - Server error

Error response format:
```json
{
  "detail": "Error message describing what went wrong"
}
```

---

## Rate Limiting

Currently, no rate limiting is implemented. Future versions may include:
- Per-IP rate limits
- API key-based quotas
- WebSocket connection limits

---

## CORS

CORS is configured to allow requests from:
- `http://localhost:5173` (Vite dev server)
- `http://localhost:3000` (Alternative dev port)

Configure additional origins in `backend/config.py`.

---

## Interactive API Documentation

FastAPI provides interactive API documentation:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

These interfaces allow you to test all endpoints directly in your browser.
