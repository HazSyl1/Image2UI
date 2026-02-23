---
applyTo: 'src/store/**/*.ts'
---

# CLEP_UI – Redux Toolkit Guidelines

`src/store/store.ts` is already configured with `configureStore`; these rules standardize how new slices and thunks are added.

## Core Rules

- Use Redux Toolkit (`createSlice`, `createAsyncThunk`, `createSelector`) for all slices.
- Define a `State` interface, `initialState`, reducers, and `extraReducers` in every slice file.
- Async work lives in thunks — components dispatch thunks, never call API modules directly.
- Fully type thunks: `createAsyncThunk<Return, Payload, { state: RootState; rejectValue: string }>`.
- Export typed selectors built with `createSelector` for memoization when needed.
- Export the reducer (e.g. `featureReducer`) and actions; do not export the raw slice object.
- Keep slice files self-contained: no unrelated logic, no side effects inside reducers.
- Screenshot-derived UI requests default to **local state + mock data**. Create new slices/thunks only when the user explicitly asks for persisted state or backend wiring.

## Slice Blueprint (aligned with existing store)

```ts
import {
  createSlice,
  createAsyncThunk,
  createSelector,
  type PayloadAction,
} from '@reduxjs/toolkit'

import api from '../../api/api'
import type { RootState } from '@store/store'
import type { Feature } from '@types/common.types'

interface FeatureState {
  items: Feature[]
  status: 'idle' | 'loading' | 'succeeded' | 'failed'
  error: string | null
}

const initialState: FeatureState = {
  items: [],
  status: 'idle',
  error: null,
}

export const fetchFeatures = createAsyncThunk<
  Feature[],
  void,
  { state: RootState; rejectValue: string }
>('feature/fetchFeatures', async (_payload, { rejectWithValue }) => {
  try {
    const items = await api.get<Feature[]>('/features')
    return items
  } catch (error) {
    return rejectWithValue(
      error instanceof Error ? error.message : 'Failed to fetch features'
    )
  }
})

const featureSlice = createSlice({
  name: 'feature',
  initialState,
  reducers: {
    reset: () => initialState,
    setError: (state, action: PayloadAction<string | null>) => {
      state.error = action.payload
    },
  },
  extraReducers: builder => {
    builder
      .addCase(fetchFeatures.pending, state => {
        state.status = 'loading'
        state.error = null
      })
      .addCase(fetchFeatures.fulfilled, (state, action) => {
        state.status = 'succeeded'
        state.items = action.payload
      })
      .addCase(fetchFeatures.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.payload ?? 'Unknown error'
      })
  },
})

export const { reset, setError } = featureSlice.actions
export const featureReducer = featureSlice.reducer

// Selectors
const selectFeatureState = (state: RootState) => state.feature

export const selectFeatures = createSelector(
  [selectFeatureState],
  feature => feature.items
)

export const selectFeatureStatus = createSelector(
  [selectFeatureState],
  feature => feature.status
)
```

## Additional Rules

- Keep selectors pure — no API calls, no timers or side effects.
- Use typed hooks from `src/store/hooks.ts` (`useAppDispatch`, `useAppSelector`) in all components.
- Always handle rejected thunk values via `rejectWithValue` and show user-friendly messages in the UI.
- Reset pagination or filters when appropriate; avoid unbounded growth of state shape over time.
- When a screenshot drives the UI, leave clear TODOs near components describing how Redux wiring will plug in later rather than prematurely adding store state.
