# CLEP_UI Agentic Workflow

An AI-powered UI generation system that converts screenshots or descriptions into production-ready React components using a multi-agent orchestration pattern.

## Overview

This project implements a **multi-agent agentic workflow** for generating React UI from visual designs. Instead of a single monolithic AI prompt, the system uses specialized subagents that work in parallel, each focusing on a specific aspect of UI analysis and generation.

### Why This Architecture?

| Challenge                                          | Solution                                                                     |
| -------------------------------------------------- | ---------------------------------------------------------------------------- |
| Screenshots contain many dimensions of information | **Parallel analysis** - 4 specialized analyzers run simultaneously           |
| AI can miss edge cases                             | **Human-in-the-loop** - approval gates before implementation                 |
| Large codebases are hard to navigate               | **Component Mapper** - searches existing components before creating new ones |
| Generated code may have issues                     | **Evaluator + Refactorer** - automated quality assurance loop                |
| Consistency across components                      | **Design tokens & conventions** - enforced through instruction files         |

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           UI GENERATOR (Orchestrator)                       │
│                     Human's single point of contact                         │
└─────────────────────────────────┬──────────────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │     STEP 1: GATHER        │
                    │     REQUIREMENTS          │ ◄─── Human Input
                    │     (Human in the Loop)   │
                    └─────────────┬─────────────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌───────────────┐   ┌─────────────────────┐   ┌───────────────────┐
│    LAYOUT     │   │    COMPONENT        │   │   INTERACTION     │
│   ANALYZER    │   │      MAPPER         │   │    ANALYZER       │
│               │   │                     │   │                   │
│ • Structure   │   │ • Existing search   │   │ • Click/type/     │
│ • Regions     │   │ • New components    │   │   toggle events   │
│ • Spacing     │   │ • Import paths      │   │ • State needs     │
│ • Templates   │   │ • Atomic levels     │   │ • Event flows     │
└───────────────┘   └─────────────────────┘   └───────────────────┘
        │                         │                         │
        │                         │                         │
        │           ┌─────────────┴─────────────┐           │
        │           │      DATA SHAPE           │           │
        │           │       ANALYZER            │           │
        │           │                           │           │
        │           │ • TypeScript interfaces   │           │
        │           │ • Mock data               │           │
        │           │ • API contracts           │           │
        │           └───────────────────────────┘           │
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │   STEP 3: SYNTHESIZE      │
                    │   & APPROVE               │ ◄─── Human Approval
                    │   (Human in the Loop)     │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │   STEP 4: IMPLEMENT       │
                    │   (Implementer Agent)     │
                    │                           │
                    │ • Creates .tsx files      │
                    │ • Creates .styles.ts      │
                    │ • Creates .types.ts       │
                    │ • Generates mock data     │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │   STEP 5: EVALUATE        │
                    │   (Evaluator Agent)       │
                    │                           │
                    │ • TypeScript errors       │
                    │ • Accessibility           │
                    │ • Naming conventions      │
                    │ • Theme token usage       │
                    └─────────────┬─────────────┘
                                  │
                         Issues?  │
                    ┌─────────────┴─────────────┐
                    │   STEP 6: REFACTOR        │ ◄─── Human Approval
                    │   (Refactorer Agent)      │
                    │                           │
                    │ • Fix critical issues     │
                    │ • Apply conventions       │
                    │ • Preserve behavior       │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │   STEP 7: SUMMARY         │
                    │                           │
                    │ • Files created           │
                    │ • Routing instructions    │
                    │ • TODOs for future work   │
                    └───────────────────────────┘
```

## Subagents

### Analysis Phase (Run in Parallel)

| Agent                    | File                                           | Responsibility                                                                    |
| ------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------- |
| **Layout Analyzer**      | `.github/agents/layout-analyzer.agent.md`      | Identifies layout structure, regions, spacing patterns, and which template to use |
| **Component Mapper**     | `.github/agents/component-mapper.agent.md`     | Searches codebase for existing components to reuse; flags new ones needed         |
| **Interaction Analyzer** | `.github/agents/interaction-analyzer.agent.md` | Maps every interactive element, state requirements, and event flows               |
| **Data Shape Analyzer**  | `.github/agents/data-shape-analyzer.agent.md`  | Defines TypeScript interfaces, mock data, and API contract sketches               |

### Implementation Phase (Sequential)

| Agent           | File                                  | Responsibility                                                              |
| --------------- | ------------------------------------- | --------------------------------------------------------------------------- |
| **Implementer** | `.github/agents/implementer.agent.md` | Creates all component files following project conventions                   |
| **Evaluator**   | `.github/agents/evaluator.agent.md`   | Reviews generated code for errors, accessibility, and convention compliance |
| **Refactorer**  | `.github/agents/refactorer.agent.md`  | Fixes issues found by the Evaluator while preserving behavior               |

### Orchestrator

| Agent            | File                             | Responsibility                                                   |
| ---------------- | -------------------------------- | ---------------------------------------------------------------- |
| **UI Generator** | `.github/agents/ui-gen.agent.md` | Coordinates the entire workflow; human's single point of contact |

## Usage

### Prerequisites

- VS Code with GitHub Copilot Chat extension
- Copilot Chat configured to use agent mode

### Basic Usage

1. **Open Copilot Chat** in VS Code
2. **Switch to Agent mode** (select the UI Generator agent or use `/ui-gen`)
3. **Attach a screenshot** or describe the UI you want to build
4. **Answer the clarifying questions** (feature name, data approach, interactions needed)
5. **Review the implementation plan** and approve or request changes
6. **Wait for implementation** and review the evaluation results
7. **Approve refactoring** if issues are found

### Example Interaction

```
User: [attaches screenshot of admin dashboard]
      Create this admin dashboard page

Agent: I see an admin dashboard with:
       - Left sidebar navigation
       - Header with user info
       - Main content area with data table
       - Filter controls above the table

       A few questions:
       1. What should the feature name be? (e.g., "admin_dashboard")
       2. Should this use mock data or wire to Redux/API?

User: Call it "users_management", use mock data for now

Agent: [Runs 4 analyzers in parallel...]
       [Presents synthesized implementation plan...]

       Does this plan look correct? Any changes?

User: Looks good, proceed

Agent: [Runs Implementer...]
       [Runs Evaluator...]

       Created 8 files. Evaluator found 2 warnings:
       - Missing data-testid on FilterBar
       - Hard-coded color in StatusBadge

       Should I fix these issues?

User: Yes

Agent: [Runs Refactorer...]

       Done! Files created:
       - src/pages/users_management/users_management.page.tsx
       - src/organisms/users_table/users_table.organism.tsx
       - ...

       To add routing, update src/App.tsx:
       import { UsersManagementPage } from '@pages/users_management';
       <Route path="/users" element={<UsersManagementPage />} />
```

## Project Structure

```
.github/
├── agents/                          # Subagent definitions
│   ├── ui-gen.agent.md              # Orchestrator
│   ├── layout-analyzer.agent.md     # Layout analysis
│   ├── component-mapper.agent.md    # Component reuse
│   ├── interaction-analyzer.agent.md # Behavior analysis
│   ├── data-shape-analyzer.agent.md # Type definitions
│   ├── implementer.agent.md         # Code generation
│   ├── evaluator.agent.md           # Quality assurance
│   └── refactorer.agent.md          # Issue fixing
├── instructions/                    # Convention rules
│   ├── React.instructions.md        # React patterns
│   ├── Redux.instructions.md        # State management
│   ├── Styling.instructions.md      # Styled Components
│   ├── API.instructions.md          # Axios conventions
│   ├── Tests.instructions.md        # Testing standards
│   └── DesignTokens.instructions.md # Theme token reference
├── prompts/                         # Reusable prompts
│   ├── ui-from-screenshot.prompt.md # Screenshot → UI
│   ├── new-page.prompt.md           # Create new page
│   ├── new-organism.prompt.md       # Create organism
│   ├── new-molecule.prompt.md       # Create molecule
│   └── ...                          # Other scaffolding prompts
└── copilot-instructions.md          # Global project context
```

## Tech Stack

| Technology        | Version | Purpose                    |
| ----------------- | ------- | -------------------------- |
| React             | 19      | UI library                 |
| TypeScript        | strict  | Type safety                |
| Redux Toolkit     | latest  | State management           |
| Styled Components | 6       | CSS-in-JS styling          |
| Vite              | 7       | Build tooling              |
| React Router DOM  | 7       | Routing                    |
| Axios             | latest  | HTTP client                |
| Material UI       | latest  | Component library fallback |

## Design System

The project follows **Atomic Design** methodology:

```
Pages → Templates → Organisms → Molecules → Atoms
```

### Path Aliases

| Alias             | Path             | Usage                  |
| ----------------- | ---------------- | ---------------------- |
| `@styled_atoms/*` | `src/@atoms/`    | Styled atom components |
| `@molecules/*`    | `src/molecules/` | Molecule components    |
| `@organisms/*`    | `src/organisms/` | Organism components    |
| `@templates/*`    | `src/templates/` | Layout templates       |
| `@pages/*`        | `src/pages/`     | Page components        |
| `@store/*`        | `src/store/`     | Redux store            |
| `@utils/*`        | `src/utils/`     | Utility functions      |

### Theme Tokens

All styling must use theme tokens (no hard-coded values):

```tsx
// ✅ Correct
background-color: ${({ theme }) => theme.colors.backgroundPaper};
padding: ${({ theme }) => theme.spacing.lg};

// ❌ Wrong
background-color: #ffffff;
padding: 24px;
```

## Key Features

### Parallel Analysis

The 4 analyzers run concurrently, dramatically reducing time compared to sequential analysis:

- ~4x faster than running each analyzer sequentially
- Each analyzer focuses on its specialty for better accuracy
- Results are synthesized before implementation

### Human-in-the-Loop

Approval gates ensure human oversight:

1. **Requirements** - Human confirms feature scope
2. **Implementation Plan** - Human approves before code generation
3. **Evaluation Results** - Human decides whether to fix issues

### Component Reuse

The Component Mapper searches the existing codebase before suggesting new components:

1. Searches `src/@atoms/` for existing atoms
2. Searches `src/molecules/` and `src/organisms/`
3. Searches `@epam/reactjs-common` library
4. Only flags new components when nothing suitable exists

### Quality Assurance Loop

The Evaluator checks against 9 quality dimensions:

1. TypeScript correctness
2. Naming conventions
3. Project structure
4. React patterns
5. Styling standards
6. Accessibility
7. Component reuse
8. State & data handling
9. Code quality

## Best Practices

### For Users

- **Attach high-quality screenshots** with visible UI elements
- **Be specific about interactions** (which buttons are functional, which are decorative)
- **Specify data approach upfront** (mock vs Redux/API)
- **Review implementation plans carefully** before approving

### For Extending the Workflow

- **Add new analyzers** when you need a new analysis dimension
- **Update instruction files** when conventions change
- **Keep agents focused** - each agent should do one thing well
- **Test with edge cases** - complex layouts, many interactions, dense data

## Troubleshooting

| Issue                                  | Solution                                                          |
| -------------------------------------- | ----------------------------------------------------------------- |
| Analyzer fails                         | Orchestrator re-runs once; if still failing, compensates manually |
| Wrong component suggested              | Provide specific component name in initial requirements           |
| Missing interactions                   | Describe which elements should be functional in your request      |
| TypeScript errors after implementation | Evaluator detects; Refactorer fixes                               |
| Hard-coded values                      | Evaluator flags; Refactorer applies theme tokens                  |

## Contributing

1. Follow the existing instruction file format when adding new rules
2. Update agents when project conventions change
3. Test with representative screenshots before committing agent changes
4. Keep the README updated with any workflow changes

---

_Generated UI, powered by multi-agent orchestration_
