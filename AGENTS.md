# Agent Working Guide

## Scope

This file applies to the entire repository unless a more local `AGENTS.md`
provides additional instructions.

## Source of truth

- Requirements: `docs/requirements/`
- Architecture decisions: `docs/decisions/`
- Current architecture: `docs/architecture/`
- Active implementation plans: `docs/plans/`

## Canonical commands

Run commands from the repository root unless noted otherwise.

```text
Restore .NET:  dotnet restore MyApp1.slnx
Install web:   npm ci --prefix frontend
Run:           aspire run
Build .NET:    dotnet build MyApp1.slnx
Build web:     npm run build --prefix frontend
Test:          dotnet test MyApp1.slnx
Lint web:      npm run lint --prefix frontend
```

There are no automated test projects yet. The `dotnet test` command is retained
as the canonical entry point and should begin exercising tests when a test
project is added to the solution.

## Working rules

- Keep the React/Vite UI, ASP.NET API, Aspire orchestration, and Redis integration
  aligned when a change crosses their boundaries.
- Preserve the relative `/api/weatherforecast` contract unless the frontend and
  backend are changed together.
- Treat the generated forecast as demo data; do not imply that it is live
  weather data unless a real provider is intentionally introduced.
- Prefer targeted changes and the smallest relevant validation.
- Reuse existing language and framework patterns; avoid unrelated refactoring.
- Do not modify generated build output or dependency lockfiles without the
  corresponding dependency or tool change.
- Do not commit secrets, connection strings, tokens, or local `.env` files.
- Update durable documentation when behavior, architecture, or workflow changes.

## Completion

Report changed behavior, meaningful tradeoffs, and the exact validation performed.
