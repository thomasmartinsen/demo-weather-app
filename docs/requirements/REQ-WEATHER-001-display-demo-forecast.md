# REQ-WEATHER-001: Display a five-day demo forecast

## Status

Accepted

## Outcome

A browser user can view a five-day synthetic weather forecast in Fahrenheit or
Celsius and refresh it without reloading the page.

## Rationale

This requirement provides a clear end-to-end demonstration of the React,
ASP.NET, Redis, and Aspire integration.

## Scope

- Generate and return five daily forecasts from the ASP.NET API.
- Display date, summary, and temperature for each day.
- Default to Fahrenheit and allow switching to Celsius.
- Refresh forecast data without reloading the page.
- Display accessible loading and error states.
- Mark the forecast as synthetic demo data in project documentation.

## Out of scope

- Live weather data or external weather providers.
- Location selection, persistence, accounts, or authentication.
- Historical forecasts or weather alerts.

## Acceptance criteria

1. Given the application has started, when the frontend loads, then it requests
   the server forecast and displays five forecast cards.
2. Given forecasts are visible, when the user switches temperature units, then
   the displayed values and accessible labels use the selected unit.
3. Given the frontend is visible, when the user selects Refresh, then it
   requests the forecast again and communicates loading and failure states.
4. Given the server receives `/api/weatherforecast`, when the request succeeds,
   then each item contains `date`, `temperatureC`, `temperatureF`, and `summary`.
5. Repeated successful API responses may be served from the five-second output
   cache.

## Non-functional requirements

- Performance: keep the response and rendering suitable for a small local demo.
- Availability: provide Aspire health checks for local orchestration.
- Security: do not accept user data or store sensitive information in this flow.
- Privacy: do not collect personal data.
- Accessibility: expose loading, errors, unit controls, and forecast content to
  assistive technology.
- Compatibility: preserve the relative `/api` frontend-to-server contract.

## Dependencies and assumptions

- Aspire supplies service endpoints and orchestrates Redis.
- Docker-compatible container support is available for Redis.
- The forecast is generated locally and is intentionally non-authoritative.

## Linked work

- ADRs: ADR-0001
- Issues: None
- Plans: None
- Tests: Not yet implemented
