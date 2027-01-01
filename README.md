# FIFA World Cup 2034 Dashboard

A React dashboard for monitoring crowd conditions at FIFA World Cup 2034 venues. It brings live crowd metrics, density and forecast views, camera feeds, incident response, and system availability into one interface.

## Features

- Landing page, sign in and sign up screens, and an operations dashboard
- Live crowd counts, tracked IDs, density, risk level, and incident summaries
- Crowd history, 15-minute predictions, and heatmap visualization
- Live surveillance matrix with camera connection status
- Incident acknowledgement and response team assignment
- System health and camera availability monitoring
- Responsive layout with interactive charts and 3D stadium visuals

## Requirements

- Node.js 18 or newer
- npm
- The CrowdSafe backend for live crowd data and camera functionality (optional for exploring the frontend)

## Getting started

```bash
git clone https://github.com/Rana-Elborma/FIFA-WorldCup-Dashboard.git
cd FIFA-WorldCup-Dashboard
npm install
npm run dev
```

Open the local URL printed by Vite (typically <http://localhost:5173/>).

To create a production build:

```bash
npm run build
```

## Backend connection

The dashboard requests live metrics and the MJPEG camera stream from a backend at `http://localhost:8000`. Start the backend separately and make sure it allows browser requests from the Vite development origin. The frontend currently reads these API endpoints:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/metrics/latest` | Current crowd metrics and risk level |
| `GET /api/v1/metrics/history` | Crowd metric history |
| `GET /api/v1/predictions/15min` | Short-term crowd prediction |
| `GET /api/v1/health` | Backend and AI model health |
| `GET /api/v1/heatmap` | Crowd heatmap image data |
| `GET /api/v1/stream/frame` | Annotated camera frame data |
| `GET /api/v1/stream/mjpeg` | Live MJPEG camera stream |
| `GET /api/v1/camera/connection` | Camera connection and last-frame status |
| `GET /api/v1/system/availability` | Backend uptime and camera availability |

Without a backend, the public pages and dashboard layout remain available, while live metrics, predictions, and the camera stream will show as disconnected or unavailable. Sign in and sign up use demo-only simulated success when `VITE_API_BASE_URL` is unset. Set that variable to an authentication service base URL to use the `/auth/login` and `/auth/register` routes; the current demo flow is not production authentication.

## Tech stack

- React 18 and TypeScript
- Vite
- Tailwind CSS 4
- Material UI and Radix UI components
- Recharts, Motion, Lucide icons, and Three.js

## Project structure

```text
src/
  app/
    components/   Dashboard, surveillance, alerts, and reusable UI
    context/      Client-side authentication state
    hooks/        Live crowd metrics polling
    pages/        Landing, login, signup, and dashboard screens
    services/     Crowd backend API client
  assets/         Local visual assets
  styles/         Global styles and theme
```

## Attribution

This frontend began as a Figma Make code bundle. See [ATTRIBUTIONS.md](ATTRIBUTIONS.md) for asset and source attribution details.
