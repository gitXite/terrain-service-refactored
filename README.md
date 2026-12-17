# Terrain Service

A terrain generation microservice that converts geographic coordinates and digital elevation data into 3D-printable STL models.

The service combines a Node.js/Express API with a native C terrain generation engine. Clients submit a geographic bounding box and terrain configuration and receive a generated STL model.

## Features

- Geographic terrain generation from latitude/longitude coordinates.
- Digital elevation model support (SRTM/HGT).
- Optional DTM data support will be added soon.
- Rectangular and square terrain models.
- Configurable terrain resolution.
- Adjustable vertical exaggeration.
- REST API for terrain generation.
- API key authentication.
- Rate limiting.
- Docker support.

## Architecture

The project consists of two main components:

1. **Node.js API:** Handles HTTP requests, authentication, rate limiting, parameter parsing, and STL delivery.
2. **C terrain engine:** Processes elevation data, generates terrain geometry, and exports STL files.

## Project Structure

```text
terrain-service-refactored/
├── include/
├── src/
│   ├── middleware/
│   │   ├── apiKey.js
│   │   └── rateLimiter.js
│   ├── terrain.c
│   ├── dem_hgt.c
│   └── stl_writer.c
├── hgt_files/
├── stl_files/
├── terrain_cli.c
├── index.js
├── makefile
├── Dockerfile
├── package.json
├── package-lock.json
└── README.md
```

## Requirements

- Node.js
- npm
- GCC
- GNU Make
- Digital elevation data in HGT format

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/gitXite/terrain-service-refactored.git
cd terrain-service-refactored
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=8080
TERRAIN_API_KEY=your-secret-api-key
```

| Variable | Description | Default |
|---|---|---|
| PORT | HTTP server port | 8080 |
| TERRAIN_API_KEY | API authentication key | Required |

Never commit your API key or `.env` file.

### 4. Add elevation data

Place the required HGT elevation files inside:

```text
hgt_files/
```

The terrain engine uses locally available elevation files.

### 5. Compile the terrain engine

```bash
make
```

### 6. Start the service

```bash
npm start
```

For development:

```bash
npm run dev
```

The server listens on port 8080 by default.

## API Documentation

### Generate Terrain

`POST /generate`

Generates a terrain model for a specified geographic bounding box and returns it as a binary STL file.

#### Authentication

Every request requires an API key:

```http
X-Api-Key: your-secret-api-key
```

#### Request Body

Content-Type: `application/json`

```json
{
  "nwLat": 60.15,
  "nwLng": 6.70,
  "seLat": 60.10,
  "seLng": 6.80,
  "format": "rect",
  "resolution": "auto",
  "zScale": 2.0
}
```

#### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| nwLat | Number | Yes | Northwest latitude |
| nwLng | Number | Yes | Northwest longitude |
| seLat | Number | Yes | Southeast latitude |
| seLng | Number | Yes | Southeast longitude |
| zScale | Number | Yes | Vertical exaggeration factor |
| format | String | No | Model format: rect or square |
| resolution | String | No | DEM resolution: auto, 1as, 3as, or 1m |
| baseHeight | Number | No | Model base height |
| waterDrop | Number | No | Water level drop |
| rotation | Number | No | Model rotation in degrees |

#### Default Values

| Parameter | Default |
|---|---|
| format | rect |
| resolution | auto |
| baseHeight | 2.0 |
| waterDrop | 0.5 |
| rotation | 0.0 |

#### Example Request

```bash
curl -X POST http://localhost:8080/generate \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: your-secret-api-key" \
  -d '{
    "nwLat": 60.15,
    "nwLng": 6.70,
    "seLat": 60.10,
    "seLng": 6.80,
    "format": "rect",
    "resolution": "auto",
    "zScale": 2.0
  }' \
  --output terrain.stl
```

The generated `terrain.stl` file can be opened in compatible 3D modeling software or prepared for 3D printing.

#### Successful Response

**HTTP 200 OK**

Returns the generated STL model as binary data.

Response headers:

```http
Content-Type: application/sla
Content-Disposition: attachment; filename="terrain.stl"
```

## Command-Line Interface

The terrain engine can also be used independently of the HTTP API.

### Build

```bash
make
```

### Generate a Terrain Model

```bash
./terrain_cli \
  --nw 60.15,6.70 \
  --se 60.10,6.80 \
  --format rect \
  --resolution auto \
  --zscale 2.0 \
  --output terrain.stl
```

### CLI Options

| Option | Description |
|---|---|
| --nw LAT,LNG | Northwest geographic coordinate |
| --se LAT,LNG | Southeast geographic coordinate |
| --bbox LAT1,LNG1,LAT2,LNG2 | Alternative bounding box |
| --format | rect or square |
| --resolution | auto, 1as, 3as, or 1m |
| --zscale | Vertical exaggeration |
| --base | Base height |
| --waterdrop | Water level drop |
| --rotation | Rotation in degrees |
| --dem-path | HGT data directory |
| --dtm-path | Optional DTM data directory |
| --output | Output STL filename |
| --quiet | Suppress progress output |
| --help | Display usage information |

## Docker

The repository includes a multi-stage Dockerfile.

### Build

```bash
docker build -t terrain-service .
```

### Run

```bash
docker run -d \
  --name terrain-service \
  -p 8080:8080 \
  -e TERRAIN_API_KEY=your-secret-api-key \
  terrain-service
```

The service will be available at:

```text
http://localhost:8080
```

Ensure that the required elevation data is available inside the container at `/app/hgt_files`.

## Development

### Rebuild the C Engine

```bash
make clean
make
```

### Run the Sample Test

```bash
make test
```

The sample test uses a bounding box around the Trolltunga area in Norway.

### Build the Static Library

```bash
make lib
```

Produces:

```text
libterrain.a
```

### Clean Build Artifacts

```bash
make clean
```

## Current Limitations

- Elevation data must be provided locally.
- Automatic elevation data downloading is not implemented yet.
- Terrain generation depends on the availability and coverage of elevation files.
- The API currently exposes a single terrain generation endpoint.

---

**Repository:** https://github.com/gitXite/terrain-service-refactored
