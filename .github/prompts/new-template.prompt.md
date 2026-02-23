agent: "agent"
description: "Create a layout template in CLEP_UI after asking clarifying questions and following existing template patterns"

---

# Create Template (CLEP_UI)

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

Templates should follow the existing patterns in src/templates (for example, main_layout.template.tsx) and reuse shared atoms/molecules and theme tokens.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. What is the template name and how should the component be named (for example, MainLayoutTemplate)?
2. Where should this template live (for example, in src/templates, or under a specific feature)?
3. What kind of pages will use this template (for example, dashboard pages, auth pages, detail pages)?
4. What high-level layout structure do you want (for example, header + content, header + sidebar + content, header + content + footer)?
5. Which parts should be fixed inside the template vs passed as slots/children (for example, fixed header vs header prop vs children only)?
6. Any specific responsive behavior (for example, sidebar collapses on mobile, stacked layout on small screens)?
7. Does the layout need internal UI state (for example, sidebar open/closed), or should all state be controlled by the page?

Use these answers and existing templates (especially main_layout.template.tsx) to guide the implementation. If any detail is missing or ambiguous, ask a short follow-up question.

---

## 2. Template Design (High Level)

Using the user inputs and existing templates in src/templates:

- Define the component name and props type (for example, {{TemplateName}}TemplateProps) and keep the public API small (usually children plus a few layout-related props/slots).
- Decide which regions are part of the template (for example, header, sidebar, content, footer) and which are fixed vs passed in.
- Decide basic responsive behavior (stacking, sidebar collapse) and whether any internal UI state is required.

Keep the design consistent with main_layout.template.tsx and any other templates in the project.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt imports, naming, and structure to match this project’s templates):

```tsx
import type { ReactNode } from 'react';
// import styled components and theme-aware styles from a .template.css/.styled.ts file if applicable

export interface {{TemplateName}}TemplateProps {
  children: ReactNode;
  // optional slots or flags based on user input
}

export const {{TemplateName}}Template = ({ children }: {{TemplateName}}TemplateProps) => {
  return (
    <div>
      {/* Optional header/sidebars/footers based on the chosen structure */}
      <main>{children}</main>
    </div>
  );
};
```

Move layout-specific styling into the corresponding CSS/styled file next to the template, reusing theme tokens and patterns from main_layout.template.css or other existing template styles.

---

## 4. Tests, Accessibility & Usage

When adding tests (if requested):

- Follow .github/instructions/Tests.instructions.md.
- Use React Testing Library and any shared helpers.
- Verify that children render, optional regions render when provided, and key landmarks (header/main/footer/nav) are present as expected.

Before finalizing, ensure:

- Props and types are explicit and do not use any.
- Layout structure and styling follow existing templates and design system tokens.
- Accessibility landmarks (header/main/footer/nav) are applied where appropriate.

If any of these points are uncertain, ask the user for clarification before completing the implementation.
