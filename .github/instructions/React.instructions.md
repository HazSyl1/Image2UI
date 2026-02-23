---
applyTo: '**/*.tsx'
---

# CLEP_UI – React Component Guidelines

These rules apply to components in `src/@atoms`, `components`, `molecules`, `organisms`, `templates`, and `pages`.

## Core Rules

- **UI priority:** prefer existing local atoms/molecules/organisms/templates first, then EPAM common library components, then Material UI components, and only then plain HTML elements.
- Follow Atomic Design structure where applicable: atoms → molecules → organisms → templates → pages.
- Keep logic grouped by feature; co-locate component props, types, styles, and tests.
- Prefer **named exports** for reusable components; default exports are acceptable for top-level wrappers like `App`.
- Strict TypeScript: avoid `any`; prefer `interface` for objects and `type` for unions.
- Props order: required first → optional with defaults → callbacks → `className` / `data-testid` last.
- Hook order: Redux hooks → local `useState` → derived `useMemo` → callbacks `useCallback` → effects `useEffect`.
- Always handle loading, error, and empty states with early returns for data-driven views.
- Accessibility is mandatory: semantic HTML, ARIA attributes, keyboard support, `data-testid`.

### Screenshot-derived UI Requests

- Always follow `.github/prompts/ui-from-screenshot.prompt.md` when a screenshot is supplied — the UI must be implemented, not just described.
- Use screenshot defaults: compose a real page under `src/pages/<feature>` with local state + mock data, add TODOs for future API/Redux wiring.
- Reuse existing atoms/molecules/organisms wherever possible; create new styled wrappers only if the design cannot be achieved through composition.
- Keep bespoke styling minimal and token-driven; prefer layout primitives, theme spacing, and EPAM components for visual fidelity instead of ad-hoc CSS.

## Material UI in Components

- When local atoms and EPAM components do not provide a suitable primitive (e.g. button, input, select, dialog, table, tabs), use Material UI components from `@mui/material` instead of raw HTML.
- Prefer composing MUI components inside local atoms/molecules (e.g. a `PrimaryButton` atom wrapping MUI `Button`) so pages and organisms mostly consume local primitives.
- Use the MUI theme and `sx` prop for per-instance styling of MUI components rather than inline styles or custom CSS classes.
- Keep MUI imports scoped and specific (e.g. `import { Button, TextField } from '@mui/material'`) and avoid wildcard imports.

## Component Blueprint (aligned with aliases)

```tsx
import { useMemo, useCallback, useState, useEffect } from 'react'

import { useAppDispatch, useAppSelector } from '@store/hooks'
import type { RootState } from '@store/store'

import type { ComponentNameProps } from './ComponentName.types'
import * as S from './ComponentName.styles'

export const ComponentName = ({
  requiredProp,
  optionalProp = 0,
  onAction,
  testId = 'component-name',
  className,
  children,
}: ComponentNameProps) => {
  // 1. Redux hooks
  const dispatch = useAppDispatch()
  const items = useAppSelector((state: RootState) => state.feature.items)
  const isLoading = useAppSelector(
    (state: RootState) => state.feature.status === 'loading'
  )
  const error = useAppSelector((state: RootState) => state.feature.error)

  // 2. Local state
  const [localValue, setLocalValue] = useState('')

  // 3. Derived state
  const activeItems = useMemo(
    () => items.filter(item => item.isActive),
    [items]
  )

  // 4. Callbacks
  const handleAction = useCallback(() => {
    onAction?.(localValue)
  }, [localValue, onAction])

  // 5. Effects
  useEffect(() => {
    // dispatch(fetchSomething());
  }, [dispatch])

  // 6. Early returns — loading → error → empty → render
  if (isLoading) {
    return (
      <S.LoadingContainer data-testid={`${testId}-loading`}>
        <S.Spinner aria-label="Loading" />
      </S.LoadingContainer>
    )
  }

  if (error) {
    return (
      <S.ErrorContainer data-testid={`${testId}-error`} role="alert">
        <S.ErrorMessage>{error}</S.ErrorMessage>
      </S.ErrorContainer>
    )
  }

  if (!activeItems.length) {
    return (
      <S.EmptyState data-testid={`${testId}-empty`}>
        <S.EmptyMessage>No items to display</S.EmptyMessage>
      </S.EmptyState>
    )
  }

  return (
    <S.Container
      data-testid={testId}
      className={className}
      role="region"
      aria-label="Component section"
    >
      {children}
    </S.Container>
  )
}
```

## Accessibility Checklist

- Use semantic HTML elements: `<button>`, `<nav>`, `<main>`, `<header>`, etc.
- Provide `aria-` attributes for icon buttons, alerts, and loading states.
- Use `aria-live` for dynamic content; `aria-controls` / `aria-expanded` for toggle controls.
- Ensure keyboard navigation works — Space/Enter for buttons; use `tabIndex` only when necessary.
- Add `data-testid` to all major render surfaces and states.

## Common Pitfalls to Avoid

- Over-using default exports and `any`.
- Inline styles, deeply nested ternaries, or props drilling beyond 2 levels.
- Business logic mixed directly into components instead of hooks/services.
- Mutating props or state — always use immutable patterns.
