---
name: accessible-weather-flyouts
description: Use when implementing dropdowns, selects, menus, comboboxes, filters, or location pickers in the weather app. Enforces the minimal flyout design and WCAG AA keyboard interaction rules selected for the app.
---

# Accessible Weather Flyouts

Use this skill for every dropdown-like control in `frontend/src`.

## Choose the semantics first

- Use a native `<select>` for simple single-choice input when its platform
  presentation is sufficient.
- Build a button-triggered flyout only when the feature needs richer content,
  custom presentation, filtering, or grouped choices.
- Use listbox/option semantics for selection controls and menu/menuitem
  semantics for action menus. Do not use menu semantics for ordinary form
  selection.
- Use a combobox only when the user can type to find or enter a value.
- Use a compact segmented control instead of a flyout for two to four visible,
  mutually exclusive values, including the Fahrenheit/Celsius unit picker.
  Follow the "Switches and segmented controls" rules in the
  `weather-ui-design` skill.
- Use an iOS-style on/off switch for a true binary setting. Do not use a switch
  to select one of two unrelated values.

Prefer a reusable local component when multiple flyouts share behavior. Do not
add a package without asking the user unless it comes from Microsoft, GitHub,
or an already approved vendor.

## Visual treatment

Flyouts should be minimal, calm, and unmistakably usable:

- The trigger has a clear accessible name, selected value when applicable, and
  visible disclosure indicator. A familiar, illustrative icon may replace the
  visible text label when its meaning is clear in context; otherwise keep a
  concise visible label alongside it. Never rely on a tooltip or decorative
  icon alone for an accessible name.
- Align the panel to the trigger without covering the trigger.
- Reuse the active card background, text, border, radius, spacing, and focus
  tokens from `frontend/src/App.css`.
- Prefer a subtle border and compact shadow. Avoid glass effects, oversized
  padding, or decorative motion that competes with the data.
- Mark the selected option with more than color alone, such as a check mark
  icon plus a distinct surface or weight. Keep the option's value readable.
- Include an inline, concise empty state for searches or filters with no
  results.
- For long lists, prefer a constrained scrollable panel over a page-level
  overlay. Keep the active option visible.

## Interaction contract

Every custom flyout must:

- Set `aria-haspopup`, `aria-expanded`, and `aria-controls` appropriately.
- Be operable with keyboard and pointer input.
- Open from Enter, Space, or the relevant arrow key.
- Support Up/Down navigation and Home/End when options can be focused.
- Select the active option with Enter or Space.
- Close on Escape and return focus to the trigger.
- Close on outside interaction without losing an in-progress form value unless
  that is the documented behavior.
- Preserve a visible focus indicator on the trigger and active option.
- Keep disabled options unavailable to keyboard focus and selection.
- Announce selection, loading, errors, and empty results through accessible
  names or status text.

For segmented controls, use native radio semantics where practical. Arrow keys
move and select within the group, the selected option is visually and
programmatically distinguished, and every option has a comfortable 44-by-44
CSS-pixel pointer target.

Use Escape and an outside pointer interaction consistently. Do not close a
flyout merely because focus moves within it. If tabbing out is allowed, close
the flyout and continue normal document focus order.

## Validation

Test the requested behavior plus these regressions:

- Trigger and flyout names are exposed correctly.
- Keyboard open, navigate, select, and Escape all work.
- The selected value and check indicator remain distinguishable.
- Focus returns to the trigger after Escape or selection.
- The panel stays aligned and usable at narrow widths.
- Empty, loading, and failure states do not masquerade as valid selections.
- If a segmented control changed, verify arrow-key selection, accessible
  selected state, visible focus, and touch-target sizing.
- `npm run lint --prefix frontend` and
  `npm run build --prefix frontend` pass.
