# REQ-UI-001: Select a light or dark theme

## Status

Accepted

## Outcome

A browser user can choose a light or dark appearance for the demo application.

## Scope

- Show a theme selector at the top right of the page.
- Default to light when no preference has been saved.
- Apply the selected appearance without reloading and remember it in browser
  storage for future visits.
- Keep current weather content and interactions available in both themes.

## Out of scope

- Custom palettes, scheduling, theme animations, and system-theme selection.

## Acceptance criteria

1. Given no saved preference, when the application opens, Light is selected.
2. Given the application is open, when a user selects Light or Dark, the
   interface updates without a reload and the selection is exposed to assistive
   technology.
3. Given a saved selection, when the user reloads or returns to the application,
   the selected theme remains active.
4. Given browser storage is unavailable, the user can still change the current
   appearance and is informed that the preference cannot be saved.
5. The selector is keyboard accessible and the existing forecast, refresh,
   unit selection, loading, and error states remain usable in both themes.

## Non-functional requirements

- Accessibility: the selector has an accessible group name, exposes its
  selected state, and supports keyboard navigation; both themes remain readable.
- Privacy: the preference stays in browser storage and is not sent to the API.
- Compatibility: no changes to the weather API or synthetic forecast flow.

## Linked work

- Issue: #2
- Tests: Browser verification; no automated frontend test infrastructure yet.
