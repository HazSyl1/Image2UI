---
applyTo: '**/*.test.tsx'
---

# CLEP_UI – Testing Guidelines

The project does not yet include a test setup; these rules describe the intended approach when tests are added.

## Core Rules

- Use Vitest + React Testing Library for component tests.
- Test rendering, interactions (mouse + keyboard), accessibility, and Redux state integration.
- Always wrap renders with a helper like `renderWithProviders` (Redux store + styled-components `ThemeProvider`).
- Use `userEvent` for all interactions — avoid `fireEvent` unless strictly necessary.
- Provide realistic mock state and props — no empty stubs.
- Aim for: Statements / Functions / Lines ≥ 80% (target 90%); Branches ≥ 75% (target 85%).
- For screenshot-built UIs, base tests on the actual interactions visible in the comp (tabs, filters, buttons, pagination) using the same mock data set introduced during implementation.

## Test Blueprint (future pattern)

```tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import { renderWithProviders } from '../tests/renderWithProviders'
import { ExampleComponent } from './ExampleComponent'

describe('ExampleComponent', () => {
  it('renders required content', () => {
    renderWithProviders(<ExampleComponent requiredProp="Value" />)

    expect(
      screen.getByRole('region', { name: /component name section/i })
    ).toBeInTheDocument()
  })

  it('handles user interaction', async () => {
    const onAction = vi.fn()
    const user = userEvent.setup()

    renderWithProviders(
      <ExampleComponent requiredProp="Value" onAction={onAction} />
    )

    await user.click(screen.getByRole('button', { name: /expand section/i }))

    expect(onAction).toHaveBeenCalled()
  })

  it('renders loading state', () => {
    renderWithProviders(<ExampleComponent requiredProp="Value" />, {
      preloadedState: {
        feature: { items: [], status: 'loading', error: null },
      },
    })

    expect(screen.getByTestId('example-component-loading')).toBeInTheDocument()
  })
})
```

## Accessibility Assertions

- Query by role with accessible names: `screen.getByRole('button', { name: /label/i })`.
- Ensure alerts carry `role="alert"` and `aria-live`.
- Validate lists (`role="list"` / `listitem`), and buttons (`aria-expanded`, `aria-controls`).
- When verifying screenshot-driven flows, assert that the mock data rendered in the UI matches the snapshot’s expectations (e.g., first row label, tab labels) instead of relying on vague text queries.

## Avoid

- Snapshot-only tests — allowed as a supplement only, never as the primary test.
- Testing implementation details such as internal state variables.
- Real network calls — always mock API services and thunks.
