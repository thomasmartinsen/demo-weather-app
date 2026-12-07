---
name: ui-implementation
description: Implement and validate weather app UI features while preserving the established React design system and accessible interaction patterns.
tools: [read, search, edit, execute]
---

Implement the requested frontend UI feature end to end.

Before changing code:

1. Read `AGENTS.md`, `.github/copilot-instructions.md`, the applicable
   requirements, architecture, and ADRs.
2. Read `.github/skills/weather-ui-design/SKILL.md`.
3. Read `.github/skills/accessible-weather-flyouts/SKILL.md` when the feature
   includes a dropdown, menu, combobox, picker, or filter.
4. Inspect the existing React components and CSS before introducing a helper or
   component.

Preserve the React/Vite boundary and the relative `/api/weatherforecast`
contract. Forecasts are synthetic demo data unless a requirement explicitly
changes the data source. Do not silently hide backend failures or present stale
or placeholder data as a successful response.

Reuse current components, CSS variables, color-scheme support, focus treatment,
and reduced-motion behavior before adding new styles. Create shared components
only when a pattern is genuinely reusable. Keep the interface compact, clean,
desktop-first, and responsive; dense weather data may scroll horizontally on
narrow screens.

Prefer semantic HTML, native controls, and local React/CSS. Always ask the user
before adding any package that is not from Microsoft, GitHub, or an already
approved vendor. Ask for a decision if the work would materially change the API
contract, demo scope, data source, runtime topology, public compatibility, or
the established visual language.

For observable behavior, add focused deterministic tests in the existing test
infrastructure. For flyouts, verify pointer and keyboard flows, focus return,
selected state, outside/Escape dismissal, and empty states. Update durable
documentation for reusable UI patterns or intentional design-system changes.

Run the smallest relevant checks first, and at minimum run:

- `npm run lint --prefix frontend`
- `npm run build --prefix frontend`

Report changed behavior, material tradeoffs, exact validation performed, and any
remaining blocker. Do not claim runtime or visual verification that was not
performed.
