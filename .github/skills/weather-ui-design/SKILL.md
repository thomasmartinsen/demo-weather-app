---
name: weather-ui-design
description: Use when designing or implementing weather app React UI, including forecast cards, charts, controls, switches, location controls, navigation, forms, loading states, empty states, errors, and responsive layouts. Encodes the app's incumbent visual language and product constraints.
---

# Weather UI Design

Use this skill for new or changed UI in `frontend/src`. Preserve the existing
application identity; do not introduce a competing visual system.

## Start with the existing system

Before editing:

1. Read `AGENTS.md`, `.github/copilot-instructions.md`,
   `.github/instructions/frontend.instructions.md`, and the current requirement.
2. Inspect `frontend/src/App.tsx`, `frontend/src/App.css`, and
   `frontend/src/index.css` for existing components and tokens.
3. Reuse the smallest existing pattern that fits. Extract a shared component
   only when multiple features need the same behavior or structure.

The current interface is a clean, compact, desktop-first weather dashboard.
Its visual authority is the implemented React and CSS:

- System font stack, compact type scale, and restrained weights.
- Dark and light color-scheme variants driven by CSS custom properties.
- Purple-to-blue accent gradients for primary actions and key values.
- Light, translucent card surfaces with subtle borders and occasional backdrop
  blur.
- Rounded controls and cards, with modest rather than dramatic elevation.
- Clear negative space and semantic status colors used sparingly.
- Short, purposeful transitions with reduced-motion support.
- Visible keyboard focus using the existing `--focus-color` token.

## Component rules

- Reuse existing tokens and semantic classes before adding values. New tokens
  must have both dark and light definitions when they affect color.
- Prefer the current light-surface/card treatment in the active color scheme.
  Use borders before adding a heavy shadow.
- Keep section headings and labels concise. Preserve scanability and a compact
  hierarchy; do not inflate headings or add ornamental copy.
- Keep new controls compact, rounded, clearly labeled, and keyboard operable.
  Match the implemented control vocabulary:
  - `.toggle-option` for a selected segment in a short, mutually exclusive
    picker.
  - `.refresh-button` for a compact primary action.
  - An iOS-style pill track and circular thumb for a true on/off switch.
- Use text labels with icons for unfamiliar actions. Reserve icon-only controls
  for universally understood actions and always provide an accessible name.
- Keep loading, empty, and error states quiet and inline. Do not replace useful
  content or imply that a failed request succeeded.
- Animate only state changes that help comprehension. Do not add continuous or
  decorative motion, and preserve `prefers-reduced-motion`.

## Switches and segmented controls

Choose the control from the data model, not from how often it is called a
"switch":

- Use an iOS-style pill switch for a binary setting that is either on or off.
  Give it a continuous rounded track, a distinct circular thumb, and a short
  horizontal thumb transition. Put a small state-related icon in the thumb or
  at an end of the track when the icon makes the state easier to recognize.
  Use a native checkbox or `role="switch"` with a stable accessible name and
  an exposed on/off state.
- Use a segmented control for two to four mutually exclusive values, such as
  Fahrenheit/Celsius. Do not represent this choice as an on/off switch. The
  current `.toggle-switch` and `.toggle-option` in `frontend/src` are the
  canonical visual reference for this pattern.
- Style segmented controls as one compact rounded track with an equal,
  comfortable hit area for every option. The selected segment may use the
  purple-to-blue accent fill, a subtly raised surface, and white foreground.
  Inactive segments remain on the quiet track surface; do not render each
  option as an independent primary button.
- Put a concise icon or glyph inside each segment when available (for example,
  `°F` and `°C`). Pair unfamiliar icons with visible text; universally
  understood symbols may be icon-only if their full accessible names are
  provided.
- Move or reveal the selected surface within the shared track. Keep spacing
  balanced, corners consistent with the track, and transitions brief. Do not
  use a large shadow, wide gaps, or decorative effects around individual
  segments.
- Use native radio inputs or `radiogroup`/`radio` semantics for segmented
  selectors. Support arrow-key navigation, expose the selected state, and keep
  `:focus-visible` on the entire active option. A visible field legend or
  accessible group label must describe what the options select.
- Preserve at least a 44-by-44 CSS-pixel pointer target. At narrow widths, let
  the segmented control grow to fill its available row rather than shrinking
  the targets.

## Responsive behavior

Design for desktop first, then preserve usability at narrower widths:

- Keep primary information and actions visible without hiding them behind
  decorative chrome.
- Let dense weather rows, timelines, and charts scroll horizontally when
  compression would reduce legibility.
- Never force the entire page wider than the viewport. The individual data
  region may scroll.
- Keep keyboard focus, selected state, labels, and scroll position visible.

## Data and content constraints

- Forecasts remain synthetic demo data. Never label them as live weather unless
  a requirement explicitly adds and documents a real provider.
- Preserve the `/api/weatherforecast` response shape:
  `date`, `temperatureC`, `temperatureF`, and `summary`.
- Preserve Fahrenheit and Celsius behavior, refresh, loading, and error states.
- Do not add location selection, persistence, authentication, alerts, or
  external weather services unless the requirement changes the demo scope.

## Dependencies

Prefer semantic HTML, native controls, and local React/CSS components. Always
ask the user before adding a package that is not from Microsoft, GitHub, or an
already approved vendor.

## Completion

Run `npm run lint --prefix frontend` and
`npm run build --prefix frontend`. Add focused tests for new observable
behavior when a test setup exists. Document reusable patterns or intentional
design-system changes; do not document one-off visual adjustments.
