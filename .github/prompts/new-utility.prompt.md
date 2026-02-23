agent: "agent"
description: "Create a utility function in CLEP_UI after asking clarifying questions and following existing utils patterns"

---

# Create Utility (CLEP_UI)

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

Utilities should follow the existing patterns in src/utils (for example, dateUtil.ts, validationUtil.ts) and be small, focused, and reusable.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. What is the utility name and short purpose (one sentence)?
2. In which domain/category does it belong (for example, date/time, string, number, array/object, validation, API helpers)?
3. Where should it live (for example, in an existing file like src/utils/dateUtil.ts or as a new file under src/utils)?
4. What are the parameters (names, types, required/optional, defaults) and the expected return type? Can it throw, and can it return null/undefined?
5. Should it be a pure function (no side effects) or is it allowed to use browser APIs or other side effects? If non‑pure, what side effects are expected?
6. Are there any important edge cases or constraints (for example, empty strings/arrays, null/undefined input, boundary values)?
7. Does a similar utility already exist that we should extend instead of creating a new one?

Use these answers plus existing utils to design the function. If any detail is missing or ambiguous, ask a short follow-up question.

---

## 2. Utility Design (High Level)

Using the user inputs and existing utilities in src/utils:

- Define a clear function signature (parameters, return type, nullability) and keep the API focused.
- Decide on error/edge-case handling (throw vs fallback vs explicit error return) and stay consistent with similar utils.
- Prefer pure functions without side effects unless the user explicitly requests otherwise.
- Consider generics or type guards only when they genuinely improve type safety and mirror patterns in existing utils.

Keep naming and behavior aligned with dateUtil.ts, validationUtil.ts, or any similar helpers.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt to real name, types, and location):

```ts
// src/utils/{{utilityName}}.ts (or existing domain file)

/**
 * Short description of what this utility does.
 */
export function {{utilityName}}(/* typed parameters */): /* ReturnType */ {
  // Validate inputs if needed
  // Implement core logic
  return /* result */;
}
```

Use precise types instead of any, and reuse shared types from src/types when applicable.

---

## 4. Tests & Final Checks

When adding tests (if requested):

- Follow .github/instructions/Tests.instructions.md.
- Use the same test runner/helpers as other utils once they exist.
- Cover typical inputs, key edge cases, and clearly defined error behavior.

Before finalizing, ensure:

- The utility lives in an appropriate file under src/utils and follows existing naming patterns.
- Inputs/outputs are strongly typed, with no any.
- There is no duplication with existing utilities; reuse or extend instead where possible.

If any of these points are uncertain, ask the user for clarification before completing the implementation.
