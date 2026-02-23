agent: "agent"
description: "Create a new form in CLEP_UI, reusing existing components and asking clarifying questions"

---

# Create Form (CLEP_UI)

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

Forms should reuse existing atoms/molecules where possible (especially in src/@atoms/form and related components).

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. What is the form name and where should it live (e.g. within a specific page/organism, or in a shared forms folder)?
2. What is the purpose of the form (one short sentence)?
3. Which fields do you need (name, type, required/optional, basic validation rules)?
4. What should happen on submit (call a prop callback, dispatch a Redux thunk, call an API via src/api/api.ts, or a combination)?
5. How should initial values be provided (always empty, via props, or from Redux state)?
6. Are there any specific atoms/molecules from src/@atoms/form or other shared components that must be used (provide names/paths)?
7. Do you prefer a particular validation approach (simple inline checks, a schema library you plan to add later, or decide based on simplicity)?

Use these answers to design the form. If any detail is missing or ambiguous, ask a brief follow-up question before implementing.

---

## 2. Form Design (High Level)

Using the user inputs and any existing form-like components:

- Define a clear form component name and props (e.g. {{FormName}}Props with onSubmit, optional initialValues, and any feature-specific inputs).
- Decide how state is managed (local component state, Redux, or both) based on user preference.
- Choose validation strategy (simple inline checks vs a library the user specifies). Do not assume React Hook Form or Zod are available unless the user explicitly asks for them and confirms dependencies.
- Reuse existing atoms/molecules for fields and buttons, particularly from src/@atoms/form and related layout/content atoms.

Keep the API small and focused on the form’s purpose.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton using controlled components and local state (adapt everything to the actual fields and atoms):

```tsx
import { useState } from 'react';

export interface {{FormName}}Values {
  // define fields and types based on user input
}

export interface {{FormName}}Props {
  initialValues?: Partial<{{FormName}}Values>;
  onSubmit: (values: {{FormName}}Values) => void;
  onCancel?: () => void;
}

export const {{FormName}} = ({ initialValues, onSubmit, onCancel }: {{FormName}}Props) => {
  const [values, setValues] = useState<{{FormName}}Values>({
    // set sensible defaults and spread initialValues
    ...(initialValues as {{FormName}}Values),
  });

  const handleChange = (field: keyof {{FormName}}Values, value: unknown) => {
    setValues((prev) => ({ ...prev, [field]: value }));
  };

  const handleSubmit = (event: React.FormEvent) => {
    event.preventDefault();
    // apply simple validation here if requested
    onSubmit(values);
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Render fields using existing atoms/molecules and handleChange */}
      {/* Render submit/cancel buttons using button atoms/molecules */}
    </form>
  );
};
```

If the user confirms a specific validation or form library, adjust this structure accordingly and keep the integration minimal.

---

## 4. Final Checks

Before finalizing the form implementation:

- Props and field types are explicit and do not use any.
- The form uses existing shared components and styling patterns where appropriate.
- Submit behavior (callbacks, Redux, API) matches the user’s description.
- Accessibility basics are covered (labels connected to inputs, buttons for actions).

If any of these points are uncertain, ask the user for clarification before completing the implementation.
