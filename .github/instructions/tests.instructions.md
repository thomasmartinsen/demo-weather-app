---
description: Conventions for frontend and .NET tests
applyTo: "frontend/src/**/*.{test,spec}.{ts,tsx},**/*Tests/**/*.cs"
---

# Test Instructions

- Test externally observable behavior and API contracts.
- Cover the regression or new behavior introduced by the change.
- Include meaningful boundary and failure cases.
- Keep synthetic data and time-dependent behavior deterministic.
- Keep tests independent of Redis, external networks, and mutable global state
  unless the test is explicitly an integration test.
