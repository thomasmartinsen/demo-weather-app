# Architecture Overview

## System purpose

Demo Weather App is a small .NET Aspire sample for exploring an end-to-end
distributed application. A user opens a React interface and views five
synthetic daily weather forecasts with Celsius and Fahrenheit controls.

## Context

```mermaid
flowchart LR
    User[Browser user] --> Frontend[React and Vite frontend]
    Frontend -->|GET /api/weatherforecast| Server[ASP.NET Core server]
    Server --> Cache[Redis output cache]
    Aspire[Aspire AppHost] -. orchestrates .-> Frontend
    Aspire -. orchestrates .-> Server
    Aspire -. orchestrates .-> Cache
```

## Major components

| Component | Responsibility | Depends on |
|---|---|---|
| `frontend` | Renders forecasts, unit and theme controls, refresh, loading, and error states | `MyApp1.Server` during development |
| `MyApp1.Server` | Generates synthetic forecasts and serves the built frontend in a published container | Redis, Aspire service defaults |
| `MyApp1.AppHost` | Starts and connects the frontend, server, and Redis | Aspire resources and project references |
| Redis `cache` | Caches weather endpoint output for five seconds | Container runtime |

## Key flows

1. Aspire starts Redis, waits for it, and starts the API with a Redis reference.
2. Aspire starts Vite with the server endpoint injected for its `/api` proxy.
3. The browser requests `/api/weatherforecast`.
4. The API returns five generated daily forecasts; output caching keeps identical
   requests inexpensive for five seconds.
5. The frontend maps the JSON contract into accessible forecast cards.

For publication, the AppHost packages the frontend build into the server
container's `wwwroot`; the server hosts both the API and static files.

## Boundaries and trust zones

- Public boundary: browser-to-frontend and same-origin `/api` requests.
- Internal boundary: Aspire-injected service discovery and Redis connectivity.
- Data classification: generated demo data only; no personal or production data.
- Authentication and authorization: none; this is currently a local demo.
- Browser storage holds the user's theme preference locally; it is not sent to
  the server.

## Important constraints

- Forecast values are synthetic and must not be represented as live weather.
- The frontend contract uses `date`, `temperatureC`, `temperatureF`, and
  `summary`.
- The default user flow depends on relative `/api` URLs and the Vite proxy or
  same-origin published hosting.
- Health endpoints are mapped only in development.
- No automated test project is currently present.
