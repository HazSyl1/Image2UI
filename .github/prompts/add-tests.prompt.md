---
agent: 'agent'
description: 'Generate or scaffold tests for CLEP_UI files, asking clarifying questions and matching project conventions'
---

# Add Tests (CLEP_UI)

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

## 1. Ask the User First (No Assumptions)

Before writing or changing tests, ask the user concise clarifying questions, for example:

1. Which file or files should I add tests for?
2. Do you want to use Vitest (recommended for this Vite project) or another test runner?
3. Should I create a new test helper (e.g. renderWithProviders) if none exist, or keep the tests minimal for now?
4. Which behaviors or states are most important to cover (loading, error, empty, interactions, Redux integration, API calls)?

Wait for the user’s answers and use them to guide the test plan.

---

## 2. Analyze the Target File

After the user confirms the target file(s):

1. Identify the file type:

   - React component (.tsx)
   - Hook (name starts with use)
   - Utility function(s)
   - Redux slice / store logic
   - API module (uses src/api/api.ts)

2. Identify key behavior:

   - Inputs: props, parameters, Redux state, context
   - Outputs: DOM, return values, callbacks, dispatched actions
   - States: loading, error, empty, success
   - Side effects: API calls, navigation, localStorage

3. Look for existing tests and helpers:
   - Search for nearby _.test.tsx / _.test.ts.
   - If found, **match their style, imports, and helpers**.
   - If none exist, follow .github/instructions/Tests.instructions.md and confirm choices with the user.

---

## 3. Plan Test Location & Structure

- Co-locate tests with their target when possible:
  - ComponentName.tsx → ComponentName.test.tsx
  - util.ts → util.test.ts
- Use TypeScript in tests (.test.ts / .test.tsx).
- Use project aliases in imports where appropriate (e.g. @store, @types, @utils, @styled_atoms).
- Prefer small, focused tests with descriptive names.

If you are unsure where to place the test file, ask the user to confirm the desired location.

---

## 4. Component Test Blueprint (Adjust to Context)

When the target is a React component:

1. Use React Testing Library and the chosen runner (Vitest or Jest, as confirmed with the user).
2. Prefer:
   - A shared render helper if the project already has one; otherwise, keep setup minimal and ask the user before creating new helpers.
   - userEvent for interactions.
   - Queries by role/name/label (getByRole, getByLabelText, etc.).
3. Cover the behaviors the user requested (e.g. render, loading, error, empty, key interactions).

Minimal structure (adapt imports and runner APIs):

```tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import { ExampleComponent } from './ExampleComponent'

describe('ExampleComponent', () => {
  it('renders with required props', () => {
    // TODO: use the right render helper if one exists
    // render(<ExampleComponent requiredProp="value" />);
    // expect(screen.getByRole('region', { name: /example/i })).toBeInTheDocument();
  })
})
```

Replace TODOs with the real render helper and assertions based on the actual component and user guidance.

---

## 5. Hooks, Utilities, Redux, and API Modules

- Hooks: test initial return values, state updates, and side effects. Use a hook testing utility if one exists; if not, ask the user whether to introduce one.
- Utilities: test multiple inputs and edge cases (null, undefined, boundaries) with no any.
- Redux slices/thunks/selectors: verify initial state, reducer transitions, thunk behavior (with mocked API), and selector outputs.
- API modules: never call the real network; mock src/api/api.ts and verify that correct URLs and payloads are used and that data is transformed as expected.

If you are unsure about how a piece should behave, ask the user instead of guessing.

---

## 6. Mocking & Determinism

- Always mock network calls (via the API wrapper) and time-dependent behavior.
- For Redux integration tests, use a store configured like src/store/store.ts and initial state that matches realistic scenarios, or ask the user for concrete examples.
- Keep tests deterministic and isolated; avoid shared mutable state between tests.

When choosing between mocking libraries or patterns (e.g. vi.mock vs jest.mock), confirm with the user which runner is in use.

---

## 7. Output Requirements

When generating or updating tests:

- Use TypeScript and avoid any.
- Match the project’s folder structure, aliases, and naming.
- Keep each test focused on a clear behavior.
- Do not introduce new tools or patterns without first asking the user.

If something is unclear about behavior, setup, or expectations, pause and ask targeted questions before continuing.
