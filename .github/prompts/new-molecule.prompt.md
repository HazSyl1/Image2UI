agent: "agent"
description: "Create a Molecule component in CLEP_UI after asking clarifying questions and reusing existing atoms"

---

# Create Molecule (CLEP_UI)

## 0. Project Context (Always Apply)

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the any type

Always read and follow:

- .github/copilot-instructions.md
- .github/instructions/React.instructions.md
- .github/instructions/Redux.instructions.md
- .github/instructions/Styling.instructions.md
- .github/instructions/Tests.instructions.md
- .github/instructions/API.instructions.md

Molecules should primarily compose existing atoms/molecules (especially from src/@atoms and src/molecules) and follow existing patterns.

When designing a new molecule:

- First identify which atoms/molecules/EPAM components already exist that can be composed; avoid introducing new raw HTML structure when a suitable primitive is available.
- Only add new styled structure when the layout cannot reasonably be expressed with existing atoms/molecules, and keep it small and theme-driven.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Prefer Inference, Then Ask)

Before asking the user, infer reasonable defaults from:

- The feature/page where this molecule will be used.
- Existing folders under `src/molecules` and `src/@atoms`.

Use these defaults when possible:

- **Molecule name and location**

  - Derive a feature slug from the associated page/feature (for example, "User Profile" → `user_profile`).
  - Default folder: `src/molecules/<feature_slug>/` when such a folder exists or is appropriate; otherwise use `src/molecules/`.
  - Default file name: `<feature_slug>_<role>.molecule.tsx` (for example, `user_profile_search_bar.molecule.tsx`).
  - Default component name: `<FeatureSlugPascalCase><RolePascalCase>Molecule` (for example, `UserProfileSearchBarMolecule`).

- **Composition and state**
  - Prefer composing existing atoms/molecules from `src/@atoms`, `src/molecules`, and EPAM components instead of raw HTML.
  - Default to minimal internal UI state only when necessary (for example, open/closed or controlled input value); otherwise favour controlled props.

Only ask the user about details that cannot be inferred or when they want to override defaults. Typical questions:

1. If the inferred name/location is not acceptable, what is the molecule name and where should it live?
2. In one short sentence, what does this molecule do and when is it used?
3. Which existing atoms/molecules must it compose (names and, if helpful, paths from src/@atoms, src/molecules, or other shared components)?
4. Does it need local UI state (e.g. open/closed, selected item, input value), or should it be fully controlled by props? If state is needed, briefly describe it.
5. What props should the molecule accept (required/optional props and callback props like onChange, onClick, onSelect)?
6. Any specific accessibility requirements (roles, keyboard behavior, labels, ARIA attributes)?

Use inferred defaults plus user answers to shape the implementation. If any detail remains ambiguous, ask a short follow-up question.

---

## 2. Molecule Design (High Level)

Using the user inputs and existing patterns in src/molecules and src/@atoms:

- Define the component name and props interface ({{ComponentName}} and {{ComponentName}}Props).
- Decide whether it is controlled (value + onChange via props) or uses minimal internal state.
- Choose which atom/molecule props to expose vs keep internal for simplicity.
- Plan the layout (horizontal/vertical, spacing, alignment) and basic responsive behavior if needed.

Keep the public API small and focused on the molecule’s purpose.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt imports, props, and layout to real usage):

```tsx
import type { ReactNode } from 'react';
import { {{ComponentName}}Root } from './{{ComponentName}}.styled';
// import atoms/molecules from src/@atoms or src/molecules

export interface {{ComponentName}}Props {
  label?: ReactNode;
  // add required props and callbacks based on user input
}

export const {{ComponentName}} = ({ label }: {{ComponentName}}Props) => {
  // optional local state and handlers

  return (
    <{{ComponentName}}Root>
      {/* Compose atoms/molecules here using props and local state */}
    </{{ComponentName}}Root>
  );
};
```

Styles in {{ComponentName}}.styled.ts should follow the styling instructions and existing molecules (theme spacing, colors, etc.).

---

## 4. Tests & Final Checks (High Level)

When adding tests (if requested):

- Follow .github/instructions/Tests.instructions.md and existing molecule tests.
- Cover minimal rendering, key interactions, and basic accessibility expectations.

Before finalizing, make sure:

- Props are fully typed and do not use any.
- Composition and styling reuse existing atoms/molecules and theme tokens.
- Accessibility basics are considered (roles, labels, focus behavior).

If any of these are uncertain, ask the user for clarification before completing the implementation.
