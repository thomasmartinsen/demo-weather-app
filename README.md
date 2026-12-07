# Demo Weather App

A small .NET Aspire application that demonstrates a React frontend, an
ASP.NET Core weather API, Redis output caching, service discovery, health
checks, and OpenTelemetry wiring.

> The forecast is randomly generated demo data, not a live weather service.

Choose Light or Dark in the header. Light is the default, and the selected
theme is saved in browser storage for future visits.

## Stack

- React 19, TypeScript, and Vite
- ASP.NET Core minimal API on .NET 10
- .NET Aspire 13
- Redis output caching

## Run locally

Prerequisites are .NET 10, Node.js 22.12+ or 24, npm, the Aspire CLI, and
Docker-compatible container support for Redis.

```text
dotnet restore MyApp1.slnx
npm ci --prefix frontend
aspire run
```

Open the frontend endpoint shown in the Aspire dashboard. For development,
Aspire injects the server endpoint into Vite; Vite then proxies `/api` requests.

## Validate

```text
dotnet build MyApp1.slnx
dotnet test MyApp1.slnx
npm run build --prefix frontend
npm run lint --prefix frontend
```

No automated test projects have been added yet.

## Repository context

See [AGENTS.md](AGENTS.md) for canonical commands and
[docs/](docs/README.md) for requirements, architecture, and decisions.
