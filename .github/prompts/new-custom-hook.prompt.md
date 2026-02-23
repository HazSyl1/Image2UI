---
agent: 'agent'
description: 'Create a custom hook in CLEP_UI using existing patterns, after asking clarifying questions'
---

# Create Hook (CLEP_UI)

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

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear, ask the user:

1. What is the hook name (must start with use)?
2. What problem should this hook solve (one short sentence)?
3. Should it interact with Redux (read from store, dispatch actions, both, or neither)?
4. Will it perform async work (API calls via src/api/api.ts, timers, subscriptions)?
5. What parameters should it accept (none, simple params, or a config object)?
6. What shape should it return (object with fields like data/isLoading/error, tuple, or single value)?

Use these answers to design the hook API. If a point is ambiguous, ask a brief follow-up instead of guessing.

---

## 2. Analyze Existing Patterns

Before writing code:

1. Check for existing hooks in src/store/hooks.ts (typed Redux hooks) and any other hook files in src/.
2. Reuse typed Redux hooks (useAppDispatch, useAppSelector) instead of raw useDispatch/useSelector when Redux is involved.
3. For data fetching, prefer the shared api wrapper in src/api/api.ts rather than calling axios directly.

Mirror naming, typing, and error/loading patterns from any similar existing hook if one is found.

---

## 3. Hook Design

Based on inputs and existing patterns:

- Define a typed function named use{{HookName}}.
- Choose parameters (simple args or a config object) that match the user’s description.
- Return a typed object/tuple/single value as requested by the user (include isLoading/error/data where relevant).
- Use React hooks correctly (no conditional calls) and keep side effects inside useEffect.
- Integrate with Redux or the API layer only if explicitly requested.

Avoid any; use concrete types, interfaces, or generics.

---

## 4. Implementation Blueprint (Adapt, Keep Small)

Example skeleton for a simple stateful hook (adapt everything to the actual use case):

```ts
import { useCallback, useState } from 'react'

interface UseExampleOptions {
  // configuration options if needed
}

interface UseExampleResult {
  value: boolean
  toggle: () => void
}

export const useExample = (_options?: UseExampleOptions): UseExampleResult => {
  const [value, setValue] = useState(false)

  const toggle = useCallback(() => {
    setValue(prev => !prev)
  }, [])

  return { value, toggle }
}
```

For async hooks, follow the same structure but add isLoading/error/data state and useEffect, using api from src/api/api.ts if API calls are needed.

Ask the user to confirm any API endpoints or Redux dependencies before wiring them in.

---

## 5. Tests (If Requested)

If the user wants tests for the hook:

- Place tests following the project’s conventions (e.g. in the same folder with a .test.ts file).
- Use the tools and patterns described in .github/instructions/Tests.instructions.md.
- Mock Redux store or API modules when needed; do not perform real HTTP calls.
- Cover initial state, state changes after calling returned functions, and behavior for success/error/cleanup paths in async hooks.

Confirm the chosen test runner (Vitest or Jest) with the user before using specific mocking APIs.

---

## 6. Final Review Checklist

Before finalizing the hook:

- Name starts with use and follows React hook rules.
- Parameters and return types are explicit and do not use any.
- Any Redux or API usage goes through the existing typed hooks and api wrapper.
- The implementation matches what the user described (purpose, params, return shape).

If any of these items are uncertain, ask the user for clarification before completing the implementation.
