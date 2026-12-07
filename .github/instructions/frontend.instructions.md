---
description: Conventions for the React and TypeScript frontend
applyTo: "frontend/src/**"
---

# Frontend Instructions

- Keep components accessible with semantic HTML, labels, focus behavior, and
  useful status or error announcements.
- Keep the `WeatherForecast` client shape aligned with the server JSON contract.
- Preserve user-visible loading, error, refresh, and unit-toggle states.
- Access the backend through the relative `/api` path so Vite and same-origin
  production hosting continue to work.
- Prefer React and TypeScript types over casts; do not use `any`.
- Keep tests deterministic and avoid relying on an external mutable weather
  service.
