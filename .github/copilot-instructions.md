# Repository Instructions for GitHub Copilot

## Before changing code

- Read the nearest `AGENTS.md`, relevant requirements, and applicable ADRs.
- Search for existing frontend, API, and Aspire patterns before adding helpers.
- Treat `docs/requirements/` and `docs/decisions/` as durable project context.

## Implementation

- Preserve the React/Vite frontend, ASP.NET minimal API, and Aspire boundaries.
- Keep `/api/weatherforecast` and its JSON shape aligned across the frontend
  and backend when changing the forecast flow.
- Treat forecasts as synthetic demo data unless a requirement introduces a real
  weather provider.
- Follow the existing TypeScript and C# style and retain nullable type safety.
- Do not suppress errors, silently fall back, or present failed requests as
  successful data.
- Do not commit secrets, connection strings, production data, or generated build
  output.
- Add focused tests when a change introduces or corrects observable behavior.
- Update related documentation for intentional behavior or architecture changes.

## Validation

Use the canonical commands in `AGENTS.md` and run the smallest relevant checks
first.

## Escalation

Ask for a decision when the API contract, demo scope, public compatibility,
runtime topology, or data source changes materially.
