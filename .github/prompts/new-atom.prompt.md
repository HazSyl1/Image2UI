---
agent: 'agent'
description: 'Create a new Atom in CLEP_UI using existing patterns, after asking clarifying questions'
---

# Create Atom (CLEP_UI)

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

Atoms should align with existing patterns in src/@atoms and the EPAM design system.

Before introducing a brand new atom:

- Check `src/@atoms` and the EPAM common library for a suitable base component to wrap or extend.
- Prefer wrapping/extending an EPAM/common primitive over recreating the same behavior with raw HTML and custom CSS.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear, ask the user:

1. What is the atom name and the intended folder (e.g. src/@atoms/content/{{name}} or src/@atoms/form/{{name}})?
2. What is its purpose in one sentence (e.g. "header title", "status chip")?
3. Should it wrap an existing EPAM/common atom or be built from basic HTML elements?
4. Which key props and states do you need (e.g. variant, size, disabled, loading, selected)?
5. Any specific accessibility needs (roles, ARIA labels, keyboard behavior)?
6. Can you provide one or two example usages in JSX?

Use the answers to guide the atom design and file structure. If a detail is missing, ask a brief follow-up instead of guessing.

---

## 2. Analyze Existing Atoms

Before generating files:

1. Inspect src/@atoms and find 1–2 atoms similar in purpose (e.g. a chip, header, button-type atom).
2. Mirror their structure, for example (adjust to what you see):
   - index.atom.tsx – main component implementation.
   - index.styles.ts – styled-components styles using the theme.
   - Optional interface/translation files if the reference atom has them.
3. Note naming, prop patterns, and how the theme or EPAM components are used.

Do not introduce new patterns or filenames unless the user explicitly asks for a change.

---

## 3. Atom Design

Based on inputs and existing patterns:

- Define a clear public API (props interface) that matches the user examples.
- Choose a base element or EPAM/common component to wrap (confirm with the user if unsure).
- Ensure accessibility is appropriate for the role (e.g. button vs static label).
- Use styled-components and the project theme; avoid hardcoded colors/sizes.

Keep the API small and focused on the core use case.

---

## 4. Implementation Blueprint (Adapt, Keep Small)

Use a minimal structure similar to existing atoms, for example:

```ts
// index.atom.tsx

import type { FC, ReactNode } from 'react';
import { Container } from './index.styles';

export interface {{ComponentName}}Props {
  children: ReactNode;
  // add other props agreed with the user
}

export const {{ComponentName}}: FC<{{ComponentName}}Props> = ({ children }) => {
  return <Container>{children}</Container>;
};
```

```ts
// index.styles.ts

import styled from 'styled-components'

export const Container = styled.div`
  /* Use theme tokens and match similar atoms */
`
```

Adapt imports, naming, and props to exactly match the chosen reference atom and user requirements.

---

## 5. Final Review Checklist

Before finalizing the new atom:

- Folder and file names follow the same pattern as the reference atom in src/@atoms.
- Exports are named and types do not use any.
- Styling uses styled-components and the existing theme / EPAM design tokens.
- Props and examples match what the user asked for.
- Accessibility is considered for interactive atoms.

If any of these points are uncertain, ask the user to confirm before completing the implementation.
