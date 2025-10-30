# Urban Micro-Climate Monitoring System

A real-time hyper-local "comfort map" system that analyzes public webcam feeds to infer micro-climate conditions like sun exposure, wind, and wetness that traditional weather stations don't capture.

## Overview

This system uses computer vision to analyze public webcam images and provide real-time micro-climate data for urban areas. It's designed to help:

- City planners understand how urban design affects local conditions
- Delivery services route couriers through more comfortable areas
- The public find the most pleasant walking paths at any given time

## Features

### Real-time Data Pipeline
- Asynchronous webcam image ingestion
- Computer vision analysis for multiple environmental factors
- WebSocket-based live updates
- Automatic monitoring with configurable intervals

### Environmental Analysis
- **Sun Exposure**: Detects brightness and saturation levels
- **Wind Indicators**: Analyzes motion and edge patterns
- **Wetness Detection**: Identifies surface moisture from visual cues
- **Visibility**: Calculates atmospheric clarity
- **Comfort Index**: Composite score combining all factors

### Interactive Map Dashboard
- Real-time visualization using Leaflet maps
- Color-coded comfort indicators
- Detailed per-location metrics
- Live connection status
- Manual refresh capability

### API Endpoints
- RESTful API for all micro-climate data
- WebSocket support for real-time streaming
- Geospatial aggregation and interpolation
- Zone-based analysis

## Technology Stack

### Backend
- **Python 3.9+**
- **FastAPI**: High-performance async web framework
- **OpenCV**: Computer vision analysis
- **aiohttp**: Async HTTP client for webcam fetching
- **NumPy**: Numerical computations
- **Pillow**: Image processing

### Frontend
- **React 18**: Modern UI framework
- **TypeScript**: Type-safe development
- **Leaflet**: Interactive maps
- **Tailwind CSS**: Utility-first styling
- **Lucide React**: Icon system

### Infrastructure
- **Redis**: Caching recent conditions (optional)
- **PostgreSQL with PostGIS**: Historical geospatial data (optional)
- **WebSockets**: Real-time bidirectional communication

## Project Structure

```
project/
├── backend/
│   ├── main.py              # FastAPI application & endpoints
│   ├── webcam_service.py    # Webcam ingestion service
│   ├── cv_analysis.py       # Computer vision algorithms
│   ├── geospatial.py        # Geospatial aggregation engine
│   ├── models.py            # Data models
│   ├── config.py            # Configuration management
│   └── requirements.txt     # Python dependencies
│
├── src/
│   ├── components/
│   │   ├── ComfortMap.tsx   # Interactive map component
│   │   ├── MetricsPanel.tsx # Metrics dashboard
│   │   └── WebcamList.tsx   # Webcam source list
│   ├── services/
│   │   └── api.ts           # API client
│   ├── types.ts             # TypeScript type definitions
│   └── App.tsx              # Main application
│
└── README.md
```

## Installation & Setup

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file (optional):
```bash
cp .env.example .env
```

5. Start the backend server:
```bash
python main.py
```

The API will be available at `http://localhost:8000`

### Frontend Setup

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## API Documentation

### REST Endpoints

#### GET `/api/webcams`
Get all registered webcam sources.

**Response**: Array of webcam objects with location and status information.

#### POST `/api/webcams`
Register a new webcam source.

**Body**:
```json
{
  "name": "Downtown View",
  "url": "https://example.com/webcam.jpg",
  "latitude": 40.7589,
  "longitude": -73.9851,
  "city": "New York",
  "country": "USA"
}
```

#### GET `/api/readings`
Get all latest micro-climate readings.

**Response**: Array of reading objects with environmental metrics.

#### GET `/api/readings/{webcam_id}`
Get the latest reading for a specific webcam.

#### GET `/api/comfort-map`
Get all comfort map data points for visualization.

**Response**: Array of comfort points with coordinates and metrics.

#### GET `/api/zones`
Get aggregated zone data for a geographical area.

**Query Parameters**:
- `min_lat`: Minimum latitude
- `max_lat`: Maximum latitude
- `min_lon`: Minimum longitude
- `max_lon`: Maximum longitude
- `grid_size_km`: Zone grid size in kilometers (default: 2.0)

#### GET `/api/interpolate`
Interpolate comfort index for any location.

**Query Parameters**:
- `lat`: Target latitude
- `lon`: Target longitude
- `radius`: Search radius in meters (default: 5000)

#### POST `/api/trigger-update`
Manually trigger an immediate update of all webcams.

### WebSocket Endpoint

#### WS `/ws`
Real-time updates for micro-climate data.

**Message Format**:
```json
{
  "type": "update",
  "data": [...],
  "timestamp": "2025-10-04T10:30:00Z"
}
```

## Computer Vision Analysis

### Sun Exposure Algorithm
- Analyzes HSV color space for brightness
- Detects high-value (bright) pixels
- Measures saturation to distinguish sunlight from artificial light
- Score: 0-100 (higher = more sun exposure)

### Wind Detection Algorithm
- Uses Canny edge detection for movement indicators
- Compares consecutive frames for motion detection
- Analyzes edge density patterns
- Score: 0-100 (higher = more wind activity)

### Wetness Detection Algorithm
- Analyzes saturation levels (wet surfaces have low saturation)
- Detects dark areas indicating moisture
- Edge detection for surface reflections
- Score: 0-100 (higher = more wetness)

### Comfort Index Calculation
Composite score combining:
- Sun exposure (25% weight, positive)
- Cloud cover (15% weight, negative)
- Wind indicator (30% weight, negative, capped)
- Wetness score (40% weight, negative)
- Visibility (20% weight, positive)

Base score: 50, adjusted by factors above, clamped to 0-100.

## Configuration

### Backend Configuration (`backend/config.py`)

- `redis_url`: Redis connection URL for caching
- `database_url`: PostgreSQL connection URL for historical data
- `cors_origins`: Allowed CORS origins for frontend
- `webcam_check_interval`: Seconds between webcam checks (default: 300)
- `analysis_retention_hours`: Hours to retain analysis data (default: 24)

### Frontend Configuration (`src/services/api.ts`)

- `API_BASE_URL`: Backend API URL (default: `http://localhost:8000`)

## Usage Examples

### Adding a Webcam Source

```bash
curl -X POST http://localhost:8000/api/webcams \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Central Park",
    "url": "https://example.com/park.jpg",
    "latitude": 40.7829,
    "longitude": -73.9654,
    "city": "New York",
    "country": "USA"
  }'
```

### Getting Comfort Map Data

```bash
curl http://localhost:8000/api/comfort-map
```

### Triggering Manual Update

```bash
curl -X POST http://localhost:8000/api/trigger-update
```

## Development

### Running Tests

```bash
# Frontend
npm run typecheck
npm run lint

# Backend
pytest  # (when tests are added)
```

### Building for Production

```bash
# Frontend
npm run build

# Backend
# Use production ASGI server like Gunicorn with Uvicorn workers
gunicorn -w 4 -k uvicorn.workers.UvicornWorker backend.main:app
```

## Future Enhancements

- Database integration for historical analysis
- Redis caching for improved performance
- Machine learning for improved environmental detection
- Support for video stream analysis (not just still images)
- Mobile application
- User authentication and personalized routes
- Weather station data integration for validation
- Air quality analysis
- Temperature estimation from visual cues
- Crowd density detection

## License

MIT License

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes with clear commit messages
4. Add tests if applicable
5. Submit a pull request

## Support

For issues, questions, or contributions, please open an issue on the repository.

## Acknowledgments

- OpenCV community for computer vision tools
- FastAPI for the excellent web framework
- Leaflet for mapping capabilities
- All contributors and testers
