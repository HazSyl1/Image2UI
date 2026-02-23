# CLEP_UI – Project Context

- **Stack:** React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios, Material UI (when available)
- **Design system:** Atomic Design + internal React common library (`@epam/reactjs-common`) + Material UI
- **Package manager:** `npm` (package-lock.json is the source of truth)
- **Exports:** Prefer **named exports**; avoid using the `any` type

For detailed guidance see:

| File                                           | Scope                                     |
| ---------------------------------------------- | ----------------------------------------- |
| `.github/instructions/React.instructions.md`   | Component patterns                        |
| `.github/instructions/Redux.instructions.md`   | State management                          |
| `.github/instructions/Styling.instructions.md` | Styled Components and design system usage |
| `.github/instructions/Tests.instructions.md`   | Testing standards (when tests are added)  |
| `.github/instructions/API.instructions.md`     | API + Axios conventions                   |
| `NAMING_CONVENTIONS.md`                        | Repository-wide naming rules              |
| `PROJECT_STRUCTURE.md`                         | Project layout and Atomic Design setup    |

## Reuse & Design System Rules (for all generated UI)

- Always prefer composing existing atoms/molecules/organisms/templates (via `@atoms/*`, `@molecules/*`, `@organisms/*`, `@templates/*`, `@styled_atoms/*`) and EPAM common library components over introducing new raw HTML elements and CSS.
- Before creating a new UI primitive, check `src/@atoms` and the EPAM common library for a suitable existing component to wrap or extend.
- Pages should be thin composition layers: they mainly wire routing and layout, compose organisms/molecules, and avoid declaring new styled-components or complex CSS unless the UI is truly page-specific.
- All new styles must use the existing theme/variables (for example, `theme.colors.*`, `theme.spacing.*`, `var(--color-*)`, `var(--spacing-*)`) instead of hard-coded colors, typography, or spacing.
- When you detect a reusable pattern while generating a page or organism, prefer introducing a molecule/atom (using the corresponding prompt) and then composing it, rather than duplicating layout or styling.

## Output & Encoding Rules

- Do not emit Unicode escape sequences like `\u00b7` in generated code, prompts, or comments; always use the literal character instead (for example, `·`).
- Never output malformed or partial `\u` sequences (for example, `\u0000b7`); these can break JSON parsing in Copilot tooling.

## UI Generation Expectations

- When generating UI from screenshots or specs, implement all clearly visible behaviours (buttons, toggles, tabs, dropdowns, pagination, search, filters) with realistic interactions using local state and/or Redux, not just static markup.
- If the behaviour of a visible control is unclear from the screenshot or description, stop and ask a targeted clarification question instead of guessing.
- Always place new components in the folders defined by PROJECT_STRUCTURE.md (atoms, molecules, organisms, templates, pages, store, api, etc.) and follow NAMING_CONVENTIONS.md for file and symbol names.
- Prefer wiring simple interactions locally first (for example, tab switching, input state, open/close of dialogs), but design APIs so they can be connected to Redux/API later without major refactors.

## Material UI Usage

- When the EPAM common library and local atoms do not cover a generic UI need (e.g. button, text field, select, dialog, table, layout container), prefer using Material UI components (`@mui/material`, `@mui/icons-material`) instead of raw HTML.
- Prefer the MUI `sx` prop and theme-based styling over ad-hoc CSS for MUI components; keep styling consistent with the existing theme (colors, spacing, typography).
- Wrap MUI components into local atoms/molecules when you need project-specific defaults, instead of scattering MUI usage directly across many pages.
