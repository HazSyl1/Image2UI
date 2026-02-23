---
agent: 'ask'
description: 'Document a CLEP_UI component, asking clarifying questions and matching project conventions'
---

# Document Component (CLEP_UI)

## 0. Project Context (Always Apply)

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the `any` type

Always read and follow:

- .github/copilot-instructions.md
- .github/instructions/React.instructions.md
- .github/instructions/Redux.instructions.md
- .github/instructions/Styling.instructions.md
- .github/instructions/Tests.instructions.md
- .github/instructions/API.instructions.md

If any information is missing or ambiguous, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, first ask:

1. Which component should I document? (path or currently open file)
2. Who is the main audience? (internal devs, design system users, both)
3. Which format do you want? (TSDoc comments in the file, a README.md next to the component, or both)
4. How detailed should it be? (minimal, standard, or comprehensive including design/a11y/performance notes)

Use the answers to decide what to generate and where to put it.

---

## 2. Analyze the Component

Before writing documentation:

1. Read the component and identify:

   - Atomic level: Atom / Molecule / Organism / Template / Page
   - Purpose (1–2 sentences)
   - Props interface (types, required vs optional, defaults)
   - Internal state and derived values
   - Integrations: Redux, routing, API calls, other CLEP_UI atoms/molecules

2. Check related files (if present):
   - Types/constants (e.g. _.types.ts, _.constants.ts)
   - Styled components / styles files (\* .styles.ts)
   - Any existing docs or examples

If you are unsure about the intended usage or edge cases, ask the user instead of guessing.

---

## 3. Documentation Structure

Keep documentation concise and focused. For each documented component include, as appropriate:

- Overview: what it does, when to use it, and when not to.
- Props: each prop name, type, required/optional, default, and behavior notes.
- Examples: basic usage plus any important variations the user requested.
- States & Behaviors: how loading/error/empty/populated states are represented (if applicable).
- Accessibility: roles, ARIA attributes, keyboard behavior.
- Styling & Theming: how it uses styled-components, theme tokens from src/theme/theme.ts, and/or primitives from @epam/reactjs-common.

Only include sections that are relevant to the actual component and the user’s requested detail level.

---

## 4. Output Blueprints (Adapt, Do Not Over-Generate)

### 4.1 TSDoc in the Component File

Use a compact TSDoc block above the component definition, for example:

```ts
/**
 * {{ComponentName}} – short description of its purpose.
 *
 * Used as a {{AtomicLevel}} within the CLEP_UI design system.
 * Describes key states (e.g. loading/error/empty) and important interactions.
 */
export const {{ComponentName}} = (props: {{PropsName}}) => {
  // ...
};
```

Fill in {{ComponentName}}, {{AtomicLevel}}, and {{PropsName}} based on the actual code.

### 4.2 README.md Next to the Component (Optional)

If the user asks for a README, keep it focused:

````md
# {{ComponentName}}

## Overview

- What it does
- When to use it

## Props

| Prop | Type | Required | Default | Description |
| ---- | ---- | -------- | ------- | ----------- |
| ...  | ...  | ...      | ...     | ...         |

## Examples

```tsx
<{{ComponentName}} /* key props here */ />
```
````

## Styling & Theming

- Uses styled-components and the CLEP_UI theme.
- Aligns with @epam/reactjs-common atoms where applicable.

```

Adapt sections to the component and user’s needs; do not include empty headings.

---

## 5. Final Checks

Before presenting the documentation:

- Verify that all public props are documented with correct types.
- Ensure examples match the real API and compile conceptually.
- Mention accessibility and styling where relevant, following .github/instructions/Styling.instructions.md.
- Avoid any and keep explanations clear and brief.

If anything about usage, behavior, or consumers is unclear, ask the user targeted follow-up questions before finalizing.
```
