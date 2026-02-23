agent: "agent"
description: "Create a Redux slice in CLEP_UI after asking clarifying questions and following existing store/API patterns"

---

# Create Redux Slice (CLEP_UI)

## 0. Project Context (Always Apply)

You are working in the CLEP_UI project.

- Stack: React 19, TypeScript (strict), Redux Toolkit, Styled Components 6, Vite 7, Axios
- Design system: Atomic Design + internal React common library (@epam/reactjs-common)
- Exports: prefer named exports; avoid using the any type

Always read and follow:

- .github/copilot-instructions.md
- .github/instructions/Redux.instructions.md
- .github/instructions/API.instructions.md
- .github/instructions/React.instructions.md
- .github/instructions/Tests.instructions.md

Slices must integrate with the existing store in src/store/store.ts and reuse the shared API wrapper in src/api/api.ts.

If anything is unclear, **ask the user specific questions instead of assuming**.

---

## 1. Gather Inputs (Ask the User)

If not already clear from the conversation, ask:

1. What is the feature name and intended state key (for example, events → events slice under state.events)?
2. What data does this slice manage (list of items, single entity, normalized entities, paginated data, or something else)?
3. Which async operations are needed (for example, fetch list, fetch by id, create, update, delete, search)?
4. Which synchronous updates are needed (for example, set filters, clear error, reset state, set selected id)?
5. Does a feature API module already exist in src/api (name/path)? If not, should we create or extend one as part of this task?
6. Do domain types already exist in src/types (name/path)? If not, what is the shape of the entity/entities?
7. How should status and error be represented (simple strings like 'idle' | 'loading' | 'succeeded' | 'failed' and string | null error, or something different)?

Use these answers plus existing slices (if any) to shape the slice. If any detail is missing or ambiguous, ask a short follow-up question.

---

## 2. Slice Design (High Level)

Using the user inputs and existing slices (if any):

- Define the state shape (for example, items array or entities/ids, status, error, and optional filters/pagination) and export it as a TypeScript interface.
- Decide which async thunks are necessary and which API functions from src/api should be reused.
- Decide which synchronous reducers are needed for local UI/state (filters, selection, reset, etc.).
- Decide on the key selectors that will be used from components/organisms/pages.

Keep naming (slice name, actions, selectors) consistent with Redux instructions and any existing slices.

---

## 3. Implementation Blueprint (Adapt, Keep Small)

Example skeleton (adapt imports, types, and operations to this project’s real paths and API):

```ts
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';
import type { PayloadAction } from '@reduxjs/toolkit';

import type { RootState } from 'src/store/store';
// import { api } from 'src/api/api';
// import type { EntityType } from 'src/types/common.types';

export interface {{FeatureName}}State {
  // items: EntityType[];
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
}

const initialState: {{FeatureName}}State = {
  // items: [],
  status: 'idle',
  error: null,
};

// Example thunk – adjust name, types, and implementation
// export const fetchSomething = createAsyncThunk<EntityType[], void, { state: RootState }>(
//   '{{featureName}}/fetchSomething',
//   async (_arg, _thunkApi) => {
//     const data = await api.get<EntityType[]>('/path');
//     return data;
//   },
// );

export const {{featureName}}Slice = createSlice({
  name: '{{featureName}}',
  initialState,
  reducers: {
    // example sync reducer
    // resetState: () => initialState,
  },
  extraReducers: (builder) => {
    // builder
    //   .addCase(fetchSomething.pending, (state) => {
    //     state.status = 'loading';
    //     state.error = null;
    //   })
    //   .addCase(fetchSomething.fulfilled, (state, action: PayloadAction<EntityType[]>) => {
    //     state.status = 'succeeded';
    //     state.items = action.payload;
    //   })
    //   .addCase(fetchSomething.rejected, (state, action) => {
    //     state.status = 'failed';
    //     state.error = action.error.message ?? 'Unknown error';
    //   });
  },
});

export const { /* reducer actions */ } = {{featureName}}Slice.actions;
export const {{featureName}}Reducer = {{featureName}}Slice.reducer;

// Selectors – adapt to real state fields
export const select{{FeatureName}}State = (state: RootState): {{FeatureName}}State =>
  state.{{featureName}};

// export const selectSomething = (state: RootState) => select{{FeatureName}}State(state).items;
```

Update import paths, types, state fields, and thunk implementations to match the actual feature and API.

---

## 4. Store Integration, Tests & Final Checks

When integrating the slice, suggest:

- Adding the reducer to src/store/store.ts under the agreed state key.
- Using existing typed hooks (from src/store/hooks.ts) to access the slice from components.

When adding tests (if requested):

- Follow .github/instructions/Redux.instructions.md and .github/instructions/Tests.instructions.md.
- Focus on reducer behavior, selectors, and basic thunk flows while mocking API calls.

Before finalizing, ensure:

- State shape and naming are consistent with other slices and Redux instructions.
- Thunks (if any) reuse the shared api wrapper and do not create new Axios instances.
- Selectors operate on RootState and expose only what components need.
- Types are explicit and do not use any.

If any of these points are uncertain, ask the user for clarification before completing the implementation.
