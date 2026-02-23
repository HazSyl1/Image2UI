agent: "agent"
description: "Create a Page in CLEP_UI after asking clarifying questions and following existing routing/layout patterns"

---

# Create Page (CLEP_UI)

## 0. Project Context (Always Apply)

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios, React Router DOM 7
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the any type

When generating a page:

- Treat the page as a thin composition layer that primarily wires routing, layout, and data into existing `@atoms`, `@molecules`, `@organisms`, `@templates`, and EPAM components.
- Prefer importing and composing existing atoms/molecules/organisms/templates and EPAM primitives instead of introducing new raw HTML structure or CSS, unless the UI is truly page-specific.

Always read and follow:

- .github/copilot-instructions.md
- .github/instructions/React.instructions.md
- .github/instructions/Redux.instructions.md
- .github/instructions/Styling.instructions.md
- .github/instructions/Tests.instructions.md
- .github/instructions/API.instructions.md

Pages should use existing layouts and compose organisms/molecules rather than reimplementing complex UI from scratch.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Prefer Inference, Then Ask)

Before asking the user, infer sensible defaults from:

- The page name or feature name mentioned in the request.
- Existing pages under `src/components/pages` (or as defined in PROJECT_STRUCTURE.md).
- Path aliases in `tsconfig.json` (for example, `@pages/*`, `@templates/*`).

Use these defaults when possible:

- **Page name and component name**

  - Derive a feature slug from the user’s description (for example, "User Profile" → folder `user_profile`).
  - Default component name: `<FeatureSlugPascalCase>Page` (for example, `UserProfilePage`).

- **Location**

  - Default file location: `src/components/pages/<feature_slug>/<feature_slug>.page.tsx`.
  - Use existing feature subfolders if they already exist (for example, reuse `src/components/pages/user_profile/` when present).

- **Routing and layout**
  - Assume React Router is already configured in `App` or a routes file.
  - Default route path: `/<feature-slug-kebab>` (for example, `/user-profile`).
  - Assume the main layout shell is provided by an existing template such as `MainLayoutTemplate`; the new page should render only the inner content and be composed into that layout via routing.

Only ask the user for details that cannot be safely inferred or when they want to override defaults. Typical questions:

1. If the inferred name is not acceptable, what is the page name and resulting component name (for example, UsersPage, DashboardPage)?
2. If the default route path is not correct, what should the route path be (for example, /users, /products/:id) and should it be protected (auth-only) or public?
3. If the default folder does not match their expectations, where should this page live in the folder structure (for example, under a specific feature folder)?
4. In one short sentence, what should users be able to see or do on this page?
5. Which existing organisms/molecules/atoms/templates must this page compose (names and, if helpful, paths from `src/@atoms`, `src/molecules`, `src/organisms`, `src/templates`, or the EPAM common library)?
6. Does the page need Redux or API data (read from store, dispatch thunks, both, or neither)? If yes, which slice/thunks/selectors or API functions should be used?
7. Are there URL parameters or query parameters it should handle (for example, :id in path, ?filter=active&page=2)?
8. Which visual states should it handle (loading, error, empty, success, unauthorized, not found)?
9. Should it use a specific layout/header pattern different from the default (for example, a particular template, breadcrumbs, or action bar)?

Use inferred defaults plus any explicit user inputs to guide the implementation. If any detail is still ambiguous, ask a short follow-up question.

---

## 2. Page Design (High Level)

Using the user inputs and existing pages/layouts:

- Define the component name (for example, {{PageName}}Page) and keep props minimal (usually route-driven pages do not need many external props).
- Decide which layout component to use (for example, the main layout template already used in App) and how the page header/title/actions should look.
- Identify which existing atoms/molecules/organisms/templates and EPAM components will be composed on this page; avoid designing new primitives in the page.
- Decide how data flows: via Redux selectors/thunks, via props from parent, or via local component state.
- Decide which visual states are needed (loading, error, empty, success, etc.) and how they will be rendered.

Keep the design consistent with other pages in CLEP_UI.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt imports, layout, routing, and state to real usage):

```tsx
import { useEffect } from 'react';
// import { useParams, useSearchParams } from 'react-router-dom';
// import { useAppDispatch, useAppSelector } from '@store/hooks';
// import { selectData, selectStatus, selectError, fetchData } from '@store/slices/...';
// import layout and navigation templates from '@templates/*'
// import organisms/molecules/atoms from '@organisms/*', '@molecules/*', '@atoms/*', and EPAM common library

export const {{PageName}}Page = () => {
  // const { id } = useParams<{ id: string }>();
  // const [searchParams] = useSearchParams();

  // const dispatch = useAppDispatch();
  // const data = useAppSelector(selectData);
  // const status = useAppSelector(selectStatus);
  // const error = useAppSelector(selectError);

  // useEffect(() => {
  //   dispatch(fetchData(/* derive params from route/query */));
  // }, [/* deps */]);

  // if (status === 'loading') {
  //   return <div>{/* Loading UI */}</div>;
  // }

  // if (status === 'error' || error) {
  //   return <div>{/* Error UI */}</div>;
  // }

  // if (!data /* or data is empty */) {
  //   return <div>{/* Empty UI */}</div>;
  // }

  return (
    <div>
      {/* Page header/title/actions using shared header/typography atoms */}
      {/* Compose existing organisms/molecules/atoms here using data and route params */}
    </div>
  );
};
```

Adjust imports to match actual aliases and layout components in this project (for example, shared layouts or navigation organisms).

---

## 4. Routing, Tests & Final Checks

When suggesting route integration, provide:

- A route definition snippet that matches the existing routing style (for example, using React Router routes in App or a routes file).
- Example navigation usage if there is a shared navigation organism.

When adding tests (if requested):

- Follow .github/instructions/Tests.instructions.md.
- Use React Testing Library and any shared helpers (for example, a renderWithProviders-style helper and router helpers if they exist).
- Cover at minimum: base rendering, key page states (loading/error/empty/success as applicable), basic URL param handling, and primary user interactions.

Before finalizing, ensure:

- The page uses existing layouts and shared components where appropriate.
- Types are explicit and do not use any.
- Data flow (Redux/API/props) and routing behavior match the user’s description and existing patterns.

If any of these points are uncertain, ask the user for clarification before completing the implementation.
