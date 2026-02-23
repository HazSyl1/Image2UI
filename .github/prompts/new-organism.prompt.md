agent: "agent"
description: "Create an Organism in CLEP_UI after asking clarifying questions and reusing existing molecules/Redux patterns"

---

# Create Organism (CLEP_UI)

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

Organisms should compose existing molecules/atoms and integrate Redux and API access using the project’s established patterns.

Before adding new layout or visual primitives in an organism:

- Prefer composing existing molecules/atoms and EPAM components; do not recreate buttons, headers, chips, or layout primitives that already exist.
- If you discover a reusable visual pattern while building an organism, consider introducing a dedicated molecule (via the molecule prompt) and then composing it here.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Prefer Inference, Then Ask)

Before asking the user, infer reasonable defaults from:

- The feature/page this organism will support (for example, from the calling page or user description).
- Existing folders under `src/organisms`.
- Existing molecules and atoms in `src/molecules` and `src/@atoms`.

Use these defaults where possible:

- **Organism name and location**

  - Derive a feature slug from the associated page/feature (for example, "User Profile" → `user_profile`).
  - Default folder: `src/organisms/<feature_slug>/` (create it if it does not exist yet).
  - Default file name: `<feature_slug>_<role>.organism.tsx` (for example, `user_profile_header.organism.tsx`, `user_profile_table.organism.tsx`).
  - Default component name: `<FeatureSlugPascalCase><RolePascalCase>Organism` (for example, `UserProfileHeaderOrganism`).

- **Composition**

  - Prefer composing existing molecules/atoms from `src/molecules`, `src/@atoms`, and EPAM components instead of introducing new primitives.

- **State and data**
  - Default to local state only and mock data for new organisms unless the surrounding page already uses a specific Redux slice or API module that should be reused.

Only ask the user for information that cannot be inferred or when they want to override defaults. Typical questions:

1. If the inferred name/location is not acceptable, what is the organism name and where should it live (e.g. under a specific feature folder)?
2. In one short sentence, what responsibility does this organism have?
3. Which existing molecules/atoms must it compose (names and, if helpful, paths from src/molecules, src/@atoms, or feature components)?
4. Should it connect to Redux (read from store, dispatch actions/thunks, both, or neither)? If yes, which slice/selectors/thunks are involved?
5. Does it need to fetch data (on mount, on user action, or both), and through which API/thunk?
6. Which UI states should it handle (loading, error, empty, populated, any additional ones)?
7. What props should it accept (ids, filters, callbacks like onSave/onCancel/onSelect, configuration flags like isEditable or pageSize)?
8. Any specific accessibility requirements (roles like navigation/region/table, keyboard behavior, ARIA attributes for state)?

Use inferred defaults plus user answers to shape the implementation. If any detail is still ambiguous, ask a short follow-up question.

---

## 2. Organism Design (High Level)

Based on the user inputs and existing organisms:

- Define the public API: component name {{ComponentName}} and props interface {{ComponentName}}Props, with clear required vs optional props.
- Decide which data comes from Redux vs props, and keep the props surface focused.
- Plan composition: which molecules/atoms are used and how they are arranged (container, header, content, footer, actions).
- Decide how to represent loading, error, empty, and populated states (and in what rendering order).
- Consider accessibility from the start (semantic container element, roles, labels, keyboard behavior).

Keep the design aligned with similar organisms already present in the project.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt imports, props, state, and layout to real usage):

```tsx
import { useEffect, useCallback } from 'react';
import { {{ComponentName}}Root } from './{{ComponentName}}.styled';
// import { useAppDispatch, useAppSelector } from 'src/store/hooks';
// import { selectSomething, fetchSomething } from 'src/store/slices/...';
// import composed molecules/atoms

export interface {{ComponentName}}Props {
  // ids, callbacks, config based on user input
}

export const {{ComponentName}} = (props: {{ComponentName}}Props) => {
  // const dispatch = useAppDispatch();
  // const data = useAppSelector(selectSomething);
  // const isLoading = useAppSelector(selectIsLoading);
  // const error = useAppSelector(selectError);

  // useEffect(() => {
  //   dispatch(fetchSomething(/* derive params from props */));
  // }, [/* deps */]);

  const handlePrimaryAction = useCallback(() => {
    // call props callbacks and/or dispatch actions
  }, [/* deps */]);

  // if (isLoading) {
  //   return <{{ComponentName}}Root data-state="loading">{/* Loading UI */}</{{ComponentName}}Root>;
  // }

  // if (error) {
  //   return <{{ComponentName}}Root data-state="error">{/* Error UI */}</{{ComponentName}}Root>;
  // }

  // if (!data /* or data.length === 0 */) {
  //   return <{{ComponentName}}Root data-state="empty">{/* Empty UI */}</{{ComponentName}}Root>;
  // }

  return (
    <{{ComponentName}}Root data-state="populated">
      {/* Compose molecules/atoms here using props and derived state */}
    </{{ComponentName}}Root>
  );
};
```

Styles in {{ComponentName}}.styled.ts should follow the styling instructions and existing organisms (theme spacing, colors, layout helpers).

Place the organism next to similar ones (for example, {{ComponentName}}.tsx, {{ComponentName}}.styled.ts, index.ts) following existing patterns in the repo.

---

## 4. Tests & Final Checks

When adding tests (if requested):

- Follow .github/instructions/Tests.instructions.md and any existing organism tests.
- Use React Testing Library and shared helpers (e.g. a renderWithProviders-style helper if present).
- Cover at minimum:
  - Rendering with required props.
  - Loading, error, empty, and populated states (if applicable).
  - Key user interactions triggering callbacks or Redux actions.
  - Basic accessibility expectations (roles, labels, main text).

Before finalizing, ensure:

- Props and any derived types are explicit and do not use any.
- Composition and styling reuse existing molecules/atoms and theme tokens.
- Redux and API usage (if any) follow the project’s established patterns.
- State handling is clear and readable (loading → error → empty → populated).

If any of these points are uncertain, ask the user for clarification before completing the implementation.
