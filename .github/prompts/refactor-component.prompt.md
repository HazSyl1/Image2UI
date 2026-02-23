agent: agent
description: Refactor an existing component in CLEP_UI after asking clarifying questions and preserving behavior

---

# Refactor Component (CLEP_UI)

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

When refactoring a component, **preserve external behavior and public API unless the user explicitly allows breaking changes**. Match existing patterns (folder structure, naming, imports, types, styling, tests).

---

## 1. Analyze Target Component

Before changing any code:

1. **Locate and read the component**

   - Open the target file (and related files if split by types/styles).
   - Identify:
     - Component type (Atom / Molecule / Organism / Template / Page / Other).
     - Public API: props, exported functions/components, default values.
     - Internal state, effects, derived values, and side‑effects.

2. **Check usage**

   - Search workspace for component usage:
     - How many places is it used?
     - Which props are commonly passed?
     - Any patterns or edge cases in usage?

3. **Review related concerns**

- Types: `*.types.ts`, shared types in `src/types`.
- Styling: Styled Components and project atoms/molecules (including EPAM-based components).
- Redux: hooks/selectors/thunks used from `src/store`.
- API: usage of the shared wrapper in `src/api/api.ts`.
- Tests: existing unit/integration tests (if any).

Summarize findings as a short **Refactor Analysis Summary** (mentally or briefly in the response):

```ts
// Component: {{ComponentName}}
// Atomic Level: [Atom | Molecule | Organism | Template | Page | Other]
// Responsibilities: one–two sentences
// Key Props:
interface {{ComponentName}}Props {
  // list main props with short comments
}
// Internal concerns:
// - State:
// - Effects:
// - Performance hotspots:
// - Accessibility concerns:
// - Error/loading/empty states:
```

---

## 2. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. **Target**

   - Which component/file needs refactoring? (path or currently open file)

2. **Issues**

   - What specific problems should be addressed?
     - [ ] Readability
     - [ ] Performance
     - [ ] Type safety
     - [ ] Accessibility
     - [ ] State/logic complexity
     - [ ] Styling/layout consistency
     - [ ] Testing/coverage
     - [ ] Other (describe)

3. **Scope**

   - How extensive can the refactor be?
     - [ ] Minor tweaks only
     - [ ] Moderate changes (no public API changes)
     - [ ] Major restructure allowed

4. **Breaking changes**

   - Are breaking API changes allowed?
     - [ ] No (must preserve current props/behavior)
     - [ ] Yes (describe acceptable changes)

5. **Tests**

- Are there existing tests that must remain valid?
- Is it acceptable to add/update tests as part of the refactor (for example, using the project’s preferred test setup when available)?

6. **Dependencies**
   - Any specific dependencies or consumers that must not be broken? (other apps, shared library usage, etc.)

Use these answers to bound the refactor.

---

## 3. Refactoring Goals & Checklist

Refactor with **small, safe, incremental steps**. Prioritize based on user goals and existing issues.

### 3.1 Code Quality

- [ ] Extract magic numbers/strings to constants
- [ ] Remove duplication (DRY)
- [ ] Simplify complex conditionals and branching
- [ ] Extract large blocks into smaller functions/components/hooks
- [ ] Improve naming (variables, functions, props)
- [ ] Remove unused code and imports
- [ ] Add missing TypeScript types and generics
- [ ] Replace `any` with proper types (per project rules)

### 3.2 Performance

- [ ] Use `React.memo` for expensive or frequently rendered components where appropriate
- [ ] Memoize callbacks with `useCallback` when passed to children
- [ ] Memoize derived values with `useMemo`
- [ ] Move static values/constants outside component
- [ ] Reduce unnecessary `useEffect` usage
- [ ] Optimize list rendering (keys, virtualization if needed)
- [ ] Consider lazy loading / code splitting for heavy sub‑components

### 3.3 Hooks & Logic

- [ ] Extract custom hooks for reusable/complex logic
- [ ] Ensure hooks follow Rules of Hooks
- [ ] Correctly manage dependencies in `useEffect`, `useCallback`, `useMemo`
- [ ] Use `useRef` instead of state for non‑UI values
- [ ] Ensure proper cleanup in effects (subscriptions, timers, event listeners)

### 3.4 Accessibility (a11y)

- [ ] Use semantic HTML elements
- [ ] Add appropriate ARIA roles/attributes if needed
- [ ] Ensure keyboard navigation (focus, Enter/Space handlers)
- [ ] Manage focus for dynamic content (modals, dialogs, toasts)
- [ ] Provide meaningful labels and alt text
- [ ] Maintain or improve color contrast (via tokens/styles)

### 3.5 Error Handling & States

- [ ] Handle async errors explicitly
- [ ] Provide loading and empty states where applicable
- [ ] Use central error handling patterns (if defined)
- [ ] Avoid swallowing errors silently
- [ ] Ensure user‑friendly error messages where UI is affected

### 3.6 Testing

- [ ] Preserve existing test behavior
- [ ] Update tests for changed internal behavior (without breaking public contracts)
- [ ] Add missing tests for important logic/edge cases
- [ ] Add a11y and error scenario tests if relevant
- [ ] Avoid brittle snapshot tests; prefer behavioral assertions

---

## 4. Refactor Plan

Before changing code, define a brief plan:

1. **Identify main issues**

   - E.g. “Too many responsibilities in component”, “Repeated API call logic”, “Unnecessary re‑renders”, “Missing types”.

2. **Plan incremental steps**

   - Step 1: Improve typing and remove `any`.
   - Step 2: Extract reusable pieces (sub‑components/hooks/helpers).
   - Step 3: Optimize rendering (memoization, smaller components).
   - Step 4: Improve a11y (semantic elements, ARIA, keyboard handlers).
   - Step 5: Update/add tests as needed.

3. **Respect constraints**
   - Do not change public API unless user allowed it.
   - Keep changes localized where possible.

Communicate this plan briefly in the response when helpful.

---

## 5. Refactor Execution Guidelines

When editing the component:

1. **Types & Props**

   - Introduce/align `{{ComponentName}}Props` interface/type.
   - Tighten prop types (no `any`, use unions/enums/generics where appropriate).
   - Use `React.FC`/typed components as per `.github/instructions/React.instructions.md`.

2. **Structure & Readability**

   - Order code logically:
     1. Imports
     2. Types/interfaces
     3. Constants
     4. Hooks/custom hooks
     5. Component implementation
     6. Helper components
     7. Exports
   - Keep component body focused; move helpers outside.

3. **Styling**

   - Use Styled Components and design tokens following `.github/instructions/Styling.instructions.md`.
   - Avoid inline styles unless explicitly allowed by project patterns.

4. **Redux & Data**

   - If the component uses Redux:
     - Use typed hooks (`useAppSelector`, `useAppDispatch` or equivalents).
     - Avoid putting Redux logic in deeply nested children if it can live at a higher level.
   - Ensure consistent loading/error/empty handling across components.

5. **Backward Compatibility**
   - Keep prop names and behavior unchanged unless breaking changes are allowed.
   - If you must introduce new props, keep defaults that mimic existing behavior.

---

## 6. Output Blueprints (Refactor Diffs)

When presenting refactored code:

- Show **only the updated component and directly affected helpers**.
- Keep changes clearly scoped.
- If changes span multiple files, indicate file paths with comments as requested by the user.

Use patterns similar to this (adjust to project styles and imports):

```ts
// ...existing code...
// Refactor: improved types, extracted logic, memoization, etc.
```

### 6.1 Example: From untyped, unoptimized to typed + optimized

```ts
// ...existing code before...

// After: example pattern (adapt to CLEP_UI, not a drop‑in)
import type { FC } from 'react';
import { memo, useCallback, useMemo, useState } from 'react';
// import styled components, atoms/molecules, hooks per project patterns

export interface UserListProps {
  users: User[];
  onUserClick?: (userId: string) => void;
}

export const UserList: FC<UserListProps> = memo(({ users, onUserClick }) => {
  const [searchTerm, setSearchTerm] = useState('');

  const handleSearchChange = useCallback(
    (event: React.ChangeEvent<HTMLInputElement>) => {
      setSearchTerm(event.target.value);
    },
  );

  const filteredUsers = useMemo(() => {
    const term = searchTerm.trim().toLowerCase();
    if (!term) {
      return users;
    }

    return users.filter((user) => {
      const name = user.name.toLowerCase();
      const email = user.email.toLowerCase();
      return name.includes(term) || email.includes(term);
    });
  }, [users, searchTerm]);

  const handleUserClick = useCallback(
    (userId: string) => {
      onUserClick?.(userId);
    },
    [onUserClick],
  );

  // Loading/empty/error handling patterns as per project, if applicable

  return (
    <div>
      {/* Search input, list items, a11y enhancements, etc. */}
    </div>
  );
});

UserList.displayName = 'UserList';
```

**Important:** Adapt all examples to match **existing CLEP_UI patterns** for imports, styling, and component structure.

---

## 7. Tests & Verification

After refactoring:

1. **Run existing tests**

   - Ensure all previously passing tests still pass.
   - Update tests only when behavior is intentionally improved but still backward compatible.

2. **Add/Update tests**

   - Cover newly extracted logic (custom hooks/helpers).
   - Cover edge cases that the refactor clarifies.

3. **Manual verification (if applicable)**
   - For critical UI components, describe expected behaviors briefly so a human can verify:
     - Loading, error, empty, and success states.
     - Key user interactions and keyboard navigation.

---

## 8. Final Review Checklist

Before finalizing the refactor, verify:

- ✅ External behavior and public API are preserved (unless breaking changes were explicitly allowed and documented).
- ✅ Code is easier to read and maintain (clear structure, naming, and separation of concerns).
- ✅ TypeScript types are stricter; no `any` is introduced, and existing `any` is reduced or removed.
- ✅ Performance is not degraded; obvious re‑render issues are addressed where needed.
- ✅ Accessibility is at least as good as before, ideally improved.
- ✅ Tests pass, and coverage for complex logic is maintained or improved.
- ✅ Changes align with `.github/instructions/*.md` and existing CLEP_UI patterns.
