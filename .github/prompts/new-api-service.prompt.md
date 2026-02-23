---
agent: 'agent'
description: 'Create a typed API module for CLEP_UI using the shared Axios wrapper, after asking clarifying questions'
---

# Create API Service (CLEP_UI)

## 0. Project Context (Always Apply)

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the `any` type

Always read and follow:

- .github/copilot-instructions.md
- .github/instructions/API.instructions.md
- .github/instructions/Redux.instructions.md
- .github/instructions/React.instructions.md
- .github/instructions/Tests.instructions.md

API calls must reuse the shared Axios setup in src/api/axiosConfig.ts and the generic wrapper in src/api/api.ts.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Analyze Existing API Setup

Before creating a new service module:

1. Open src/api/axiosConfig.ts and src/api/api.ts and respect:
   - Base URL and timeout configuration.
   - Request/response interceptors (auth token, error handling).
   - The generic api wrapper methods: api.get<T>, api.post<T>, etc.
2. Look for any existing feature-specific API modules in src/api and mirror their naming and import patterns if they exist.
3. Check src/types and @types/common.types for existing domain types that can be reused.

Do not create a new Axios instance; always use axiosInstance and api from the existing files.

---

## 2. Gather Inputs (Ask the User)

If not already clear, ask the user:

1. What is the feature/entity name? (e.g. "events", "users")
2. What is the API base path? (e.g. "/events", "/api/v1/events")
3. Which operations do you need? (e.g. getAll, getById, create, update, delete, or custom endpoints)
4. Do types already exist for this entity? If yes, where? If no, ask for the field names and types.
5. Are responses flat (T) or wrapped (e.g. { items: T[]; total: number })?

Use the answers to design function names, parameters, and types. If any part of the contract is unclear, ask follow-up questions.

---

## 3. Service Design

Based on the inputs, design a small typed API module:

- Default file naming suggestion (confirm with the user): src/api/{{featureName}}.api.ts
- Export pattern: named functions such as get{{EntityPlural}}, get{{Entity}}ById, create{{Entity}}, update{{Entity}}, delete{{Entity}}.
- Each function should:
  - Call the appropriate api method (get/post/put/patch/delete).
  - Use the confirmed base path and parameters.
  - Return typed data (no any).

If the user prefers a different file name or function naming style, follow their preference.

---

## 4. Code Blueprint (Adapt to Inputs)

Example structure using the shared api wrapper (adjust all placeholders):

```ts
// src/api/{{featureName}}.api.ts

import api from './api';
import type { {{Entity}}, {{EntityCreate}}, {{EntityUpdate}} } from '@types/common.types';

const ENDPOINTS = {
  BASE: '{{basePath}}',
  BY_ID: (id: string) => `{{basePath}}/${id}`,
} as const;

export const get{{EntityPlural}} = (/* optional query params */) =>
  api.get<{{Entity}}[]>(ENDPOINTS.BASE);

export const get{{Entity}}ById = (id: string) =>
  api.get<{{Entity}}>(ENDPOINTS.BY_ID(id));

export const create{{Entity}} = (payload: {{EntityCreate}}) =>
  api.post<{{Entity}}>(ENDPOINTS.BASE, payload);

export const update{{Entity}} = (id: string, payload: {{EntityUpdate}}) =>
  api.put<{{Entity}}>(ENDPOINTS.BY_ID(id), payload);

export const delete{{Entity}} = (id: string) =>
  api.delete<void>(ENDPOINTS.BY_ID(id));
```

Ask the user to confirm:

- The base path and any query parameters.
- Whether responses are arrays, single entities, or wrapped objects.
- Whether update should use put or patch.

Only finalize the module after aligning these details with the user.

---

## 5. Types (If Needed)

If no suitable types exist yet:

- Ask the user for the entity fields and their types.
- Create or extend a types file (e.g. src/types/{{featureName}}.ts or @types/common.types) with explicit interfaces.
- Avoid any; use precise, exported TypeScript types.

Confirm with the user where they want new types to live before creating new files.

---

## 6. Tests (If Requested)

If the user also wants tests for this service:

- Follow .github/instructions/Tests.instructions.md and .github/instructions/API.instructions.md.
- Mock the api module (src/api/api.ts); do not perform real HTTP calls.
- Verify that each function:
  - Calls the correct method and URL.
  - Passes parameters and payloads correctly.
  - Returns values with the expected shape.

Ask the user which test runner is in use (Vitest or Jest) before choosing mocking APIs.

---

## 7. Final Review Checklist

Before finalizing the generated service:

- The module uses api from src/api/api.ts and does not create a new Axios instance.
- URLs, methods, and parameters match the user’s description.
- Types are explicit, exported, and do not use any.
- Naming and file placement align with user preference and existing patterns.
- (If tests were requested) Tests mock the API wrapper and remain deterministic.
