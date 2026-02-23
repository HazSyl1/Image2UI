agent: "agent"
description: "Scaffold a new feature in CLEP_UI after asking clarifying questions and reusing existing patterns"

---

# Create Feature (CLEP_UI)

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

Features should reuse existing building blocks and prompts (new-api-service, new-slice, new-page, new-form, new-organism, etc.) instead of reinventing patterns.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. What is the feature name and the main entity or concept it manages (for example, events, users, products)?
2. What operations should this feature support (for example, list, detail, create, edit, delete, custom actions)?
3. Which parts do you want generated now (API module, Redux slice, page(s), forms, organisms/molecules), and which will you create later?
4. Where should the feature live (for example, mainly under src/pages or using a feature folder under src/features/{{featureName}})?
5. Are there existing types or APIs we should reuse, or is this a brand new domain?
6. Are there any non‑functional requirements to consider (for example, requires authentication, performance‑sensitive, heavy data tables)?

Use these answers plus existing similar code in the repo to decide what to scaffold. If any detail is missing or ambiguous, ask a short follow-up question.

---

## 2. High-Level Feature Design

Using the user inputs and existing code:

- Identify whether this feature needs an API module, Redux slice, page(s), and/or forms now, and prioritize a minimal set.
- Reuse the shared api wrapper from src/api/api.ts instead of creating new Axios instances.
- Integrate Redux using src/store/store.ts and typed hooks from src/store/hooks.ts when state management is required.
- For UI, compose from existing atoms/molecules/organisms and follow the updated new-page, new-organism, new-molecule, and new-form prompts.

Keep the design as small as possible while covering the requested behavior.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

When generating code, prefer to:

- Create or extend a feature-specific API module under src/api if needed, following new-api-service.prompt.md.
- Create or extend a Redux slice under src/store/slices if needed, following new-slice.prompt.md.
- Add or extend a page under src/pages (or an agreed feature folder) using new-page.prompt.md.
- Add forms or organisms only when explicitly requested, using the dedicated prompts.

Avoid generating large amounts of boilerplate in one go; instead, suggest the next focused prompt (for example, "now run new-api-service" or "now run new-slice") when additional pieces are needed.

---

## 4. Integration & Final Checks

When describing integration:

- Explain briefly how to wire the slice into src/store/store.ts.
- Suggest how to register routes for new pages using existing routing patterns.
- Mention any navigation or layout updates if relevant.

Before considering the feature scaffold complete, ensure:

- The generated pieces follow existing naming and folder conventions.
- Types are explicit and do not use any.
- The plan for API, Redux, pages, and forms is clear and can be iterated on with the more specific prompts.

If any of these points are uncertain, ask the user for clarification before generating more code.
