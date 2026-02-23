agent: "agent"
description: "Generate CLEP_UI page/components UI from a provided screenshot, following project structure and design system"

---

# Generate UI from Screenshot (CLEP_UI)

## 0. Project Context & Fast Defaults

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios, React Router DOM 7
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the any type

Global repo-wide instructions are already available; do **not** restate them in the answer. Just follow them silently.

When generating UI from a screenshot, optimize for **fast, high‑quality output** by using these defaults instead of asking questions when information is missing:

- **Scope default:** assume a new routed page that composes organisms/molecules, unless the user clearly says otherwise.
- **Location default:** place the main page under `src/pages/<feature_name>/<feature_name>.page.tsx`, where `<feature_name>` comes from the user’s description (for example, `event_dashboard.page.tsx`). Use corresponding organisms under `src/organisms/<feature_name>/` when useful.
- **Data default:** use well‑shaped mock/static data with clear TODOs. Only wire Redux/API if the user explicitly asks.
- **Interaction default:** implement obvious local behaviours from the screenshot (tabs, filters, search, pagination, selection, open/close) using local state. Use TODO comments for anything business‑critical that needs real data.
- **Responsiveness default:** target desktop first; add simple flex/grid layout that degrades reasonably on tablet. Only design full mobile if the user asks.

Preferred primitives to avoid repo‑wide searching:

- Page layout: `MainLayoutTemplate` from `@templates/main_layout.template`.
- Page header/title: `HeaderTitleStyled` from `@styled_atoms/content/header_title/header_title.atom`.
- Primary actions: Button from `@epam/reactjs-common/atoms/form/Button`.
- Text input/search: `TextFieldOutlined` from `@styled_atoms/form/control/textfield`.
- Select/filters: `DropDownAtom` from `@styled_atoms/form/dropdown`.
- Tabs/chips: `TabsAtom` + `TabAtom` from the EPAM common library or existing local wrappers.
- Data grid/tables: `AgGridStyled` from `@styled_atoms/layout/ag_grid/ag_grid.atom` when a full table is visible.

Favor these building blocks first; do not spend time exploring alternatives unless the screenshot obviously needs something different.

---

## 1. Gather Inputs (Ask Only When Needed)

If the user already attached or described a screenshot, **do not start with a long questionnaire**.

- Prefer using the defaults from section 0 and any information already in the conversation.
- Only ask **targeted** follow‑up questions when something critical is ambiguous (for example, whether a panel is modal vs inline, or whether a control is multi‑select vs single‑select).

When clarification is truly required, keep it to at most 2–3 short, highly specific questions instead of a full checklist.

---

## 2. Analyze Screenshot & Plan (Lightweight)

Spend a **brief** internal planning step before coding:

- Identify the major layout regions (header, filters, main list/table, footer) and obvious reusable patterns.
- Map them to existing primitives and, if needed, at most a couple of new molecules/organisms under the feature folder.
- Prefer reusing and lightly configuring/styling existing pieces over creating new primitives.

You do **not** need to output a long written plan unless the user explicitly asks. A short one‑sentence summary in the final answer is enough.

---

## 3. Implementation Strategy (Respect Structure & Styling)

When implementing based on the plan:

- Follow PROJECT_STRUCTURE.md and existing patterns for where files live (pages, templates, organisms, molecules, atoms).
- For each new React component:
  - Use TypeScript with explicit, well-typed props interfaces, no any.
  - Use named exports (for example, `export const {{ComponentName}} = ...`).
  - Keep presentational components as stateless as possible; delegate state to containers or pages/organisms when feasible.
- For styles:
  - Use Styled Components 6 and the existing theme/variables (theme.colors._, theme.spacing._, var(--color-_), var(--spacing-_)).
  - Avoid hard-coded colours, spacing, typography; mirror the visual design using tokens.
  - Do not introduce new raw CSS files; only add `.styled.ts`/`.styles.ts` where necessary and page-specific.
- When building:
  - Prefer the pre‑selected primitives from section 0 and existing atoms for buttons, inputs, typography, chips, icons, layout primitives.
  - For lists, tables, cards, and filters, first look for existing molecules/organisms and extend them before creating new ones.
  - Keep pages thin: they should mostly compose organisms and handle routing/data loading.

If you discover a reusable pattern while implementing, consider extracting a new molecule/organism (using the existing prompts) and then composing it in the page, instead of duplicating layout/styling.

---

## 4. Behaviour, State & Data (Optional Wiring)

Depending on the user’s answers about data and behaviour:

- If wiring to Redux/API now:
  - Use existing slices, thunks, selectors from `src/store` where possible.
  - If new slices/thunks are needed, use the `new-slice` and `new-api-service` prompts and follow Redux/API instructions.
  - Handle loading, error, empty, and success states in organisms/presentational components as per existing patterns.
- If data is placeholder-only (the default):
  - Use mock data and clear TODO comments indicating where real data will be connected later.
  - Still design the component API (props/state shape) to be friendly for future wiring.
- For interactions (filters, modals, tabs, etc.):
  - Default to local state inside the page/organisms unless the user asks for Redux wiring.
  - Keep business logic out of low-level atoms; place it in organisms/pages.
  - Ensure every clearly interactive element visible in the screenshot has at least a meaningful local behaviour (for example, toggling active state, updating filters, switching tabs, changing pages), or a clear TODO comment if it must be wired later.

Only ask the user about Redux/API wiring if they explicitly mention backend behaviour or cross-page shared state.

---

## 5. Output Expectations

When you generate the solution:

- Create or update the appropriate files under src/ (pages, templates, organisms, molecules, atoms, styles) following folder and naming conventions from PROJECT_STRUCTURE.md and NAMING_CONVENTIONS.md.
- Use imports that respect existing aliases and paths in this project.
- Ensure the new UI composes existing design-system components wherever possible, and that all new styles use the shared theme tokens.
- If a new page is created, briefly mention where it lives and, if needed, how to plug it into routing according to existing patterns (do not invent a routing style inconsistent with the repo).
- Keep the code cohesive, readable, and idiomatic TypeScript/React, with minimal surface API and no any.
- Avoid JSON-style Unicode escape sequences (for example, `\\u00b7`) in generated code; instead, insert the literal characters directly (for example, `·`).
- Place new files under the correct Atomic Design level folders and use the naming patterns from PROJECT_STRUCTURE.md and NAMING_CONVENTIONS.md (for example, `event_dashboard.page.tsx`, `filters_panel.organism.tsx`).

Keep the **final answer concise**:

- Focus on what was created/updated and where.
- Avoid long restatements of the plan or repo rules.
- Use short bullets or a brief paragraph instead of multi‑section essays, unless the user asks for more detail.

If any key aspect of the screenshot or behaviour is still unclear and cannot be handled with reasonable defaults, pause and ask the user for **one short clarification message** instead of a long questionnaire.

```

```
