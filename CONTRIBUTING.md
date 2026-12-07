# Contributing to Demo Weather App

## Prerequisites

- .NET 10 SDK
- Node.js 22.12+ or Node.js 24
- npm
- Aspire CLI 13.4 or later
- Docker-compatible container support for the Redis resource started by Aspire

## Setup

```text
git clone https://github.com/thomasmartinsen/demo-weather-app.git
cd demo-weather-app
dotnet restore MyApp1.slnx
npm ci --prefix frontend
```

## Development

```text
aspire run
```

The Aspire dashboard reports the local endpoints. The frontend proxies
`/api` requests to the server through the service references supplied by Aspire.

```text
dotnet build MyApp1.slnx
npm run build --prefix frontend
npm run lint --prefix frontend
dotnet test MyApp1.slnx
```

The repository does not yet contain an automated test project. Add focused
tests with behavior changes and add the project to `MyApp1.slnx`.

## Workflow

1. Create or select an issue with observable acceptance criteria.
2. Create a focused branch with a short kebab-case name.
3. Update tests with behavior changes.
4. Update requirements, architecture, or ADRs when the corresponding durable
   context changes.
5. Run the relevant build, lint, and test commands before opening a pull request.
6. Keep the pull request limited to one coherent change.

## Pull requests

Include a linked issue when available, the user-visible impact, verification
performed, and screenshots for UI changes.

## Definition of done

- Acceptance criteria are met.
- Relevant builds, lint checks, and tests pass.
- Documentation is current.
- Security, accessibility, performance, and API compatibility impacts are
  considered.
- No generated output, unrelated changes, or secrets are included.
