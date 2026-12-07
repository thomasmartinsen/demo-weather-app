---
description: Conventions for the ASP.NET server and Aspire AppHost
applyTo: "MyApp1.Server/**/*.cs,MyApp1.AppHost/**/*.cs"
---

# Backend and Orchestration Instructions

- Preserve the Aspire resource names referenced by the frontend and server.
- Keep health, service discovery, caching, and OpenTelemetry behavior coherent
  with `MyApp1.AppHost` and `MyApp1.Server`.
- Keep the weather endpoint under `/api/weatherforecast` unless the frontend
  contract is changed in the same task.
- Validate inputs at trust boundaries and retain nullable type safety.
- Reuse framework problem details, health checks, and Aspire defaults before
  adding custom infrastructure.
- Do not expose development-only diagnostics in non-development environments.
- Do not add broad exception handlers that hide failures.
