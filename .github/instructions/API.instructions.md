---
applyTo: 'src/api/**/*.ts'
---

# CLEP_UI – API & Axios Guidelines

These rules align with the existing `axiosInstance` in `src/api/axiosConfig.ts` and the generic wrapper in `src/api/api.ts`.

## Core Rules

- When a UI is generated from a screenshot (see `.github/prompts/ui-from-screenshot.prompt.md`), default to **mock/static data** that mirrors the design. Only call live endpoints once explicit requirements exist.
- Respect the screenshot prompt’s directive to actually build the UI — no stub-only placeholders. Wire APIs later behind clearly marked TODOs unless the user asks for real data now.

- Reuse the shared Axios instance from `src/api/axiosConfig.ts` — do **not** create new `axios.create` instances.
- For most feature code, use the generic `api` wrapper from `src/api/api.ts` (`api.get<T>`, `api.post<T>`, etc.).
- Never use `fetch` directly — always go through `axiosInstance` / `api`.
- Type all responses with generics instead of `any` (e.g. `api.get<User[]>('/users')`).
- Keep endpoint URLs in `ENDPOINTS` objects marked `as const`.
- Read base URLs and environment-specific options from `import.meta.env` (e.g. `VITE_API_BASE_URL`).
- Do **not** hard-code secrets or environment-specific URLs in source code.

## Shared Axios Instance (existing pattern)

`src/api/axiosConfig.ts` already defines the project-standard client:

```ts
import axios, {
  AxiosError,
  AxiosResponse,
  InternalAxiosRequestConfig,
} from 'axios'

const axiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:5000/api',
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
})

axiosInstance.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = localStorage.getItem('token')
  if (token && config.headers) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

axiosInstance.interceptors.response.use(
  (response: AxiosResponse) => response,
  (error: AxiosError) => {
    // Centralized HTTP status handling (401/403/500 etc.)
    return Promise.reject(error)
  }
)

export default axiosInstance
```

When adding new behavior (e.g. extra headers or logging), extend this file instead of creating new clients elsewhere.

## Generic API Wrapper (existing pattern)

`src/api/api.ts` exposes a simple, typed wrapper around `axiosInstance`:

```ts
import { AxiosRequestConfig, AxiosResponse } from 'axios'
import axiosInstance from './axiosConfig'

const api = {
  get: async <T>(url: string, config?: AxiosRequestConfig): Promise<T> => {
    const response: AxiosResponse<T> = await axiosInstance.get<T>(url, config)
    return response.data
  },
  post: async <T>(
    url: string,
    data?: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> => {
    const response: AxiosResponse<T> = await axiosInstance.post<T>(
      url,
      data,
      config
    )
    return response.data
  },
  put: async <T>(
    url: string,
    data?: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> => {
    const response: AxiosResponse<T> = await axiosInstance.put<T>(
      url,
      data,
      config
    )
    return response.data
  },
  patch: async <T>(
    url: string,
    data?: unknown,
    config?: AxiosRequestConfig
  ): Promise<T> => {
    const response: AxiosResponse<T> = await axiosInstance.patch<T>(
      url,
      data,
      config
    )
    return response.data
  },
  delete: async <T>(url: string, config?: AxiosRequestConfig): Promise<T> => {
    const response: AxiosResponse<T> = await axiosInstance.delete<T>(
      url,
      config
    )
    return response.data
  },
}

export default api
```

All feature-specific API modules should build on this `api` object.

## Feature Endpoint Pattern

Create small, focused API modules per domain (e.g. `src/api/events.api.ts`):

```ts
import api from './api'
import type { Event, EventSummary } from '@types/common.types'

const ENDPOINTS = {
  BASE: '/events',
  BY_ID: (id: string) => `/events/${id}`,
  SUMMARY: (id: string) => `/events/${id}/summary`,
} as const

export const eventsApi = {
  getAll: () => api.get<Event[]>(ENDPOINTS.BASE),
  getById: (id: string) => api.get<Event>(ENDPOINTS.BY_ID(id)),
  getSummary: (id: string) => api.get<EventSummary>(ENDPOINTS.SUMMARY(id)),
}
```

## Error Handling Guidelines

- Let Axios interceptors in `axiosConfig.ts` handle common HTTP codes (401/403/500).
- In thunks, catch errors and return `rejectWithValue` with a user-friendly message.
- Avoid `console.log` in production code; if additional logging is required, add it in one place (the interceptor) rather than per-call.

## Avoid

- Creating additional Axios instances outside `axiosConfig.ts`.
- Hard-coding full base URLs or secrets in feature files.
- Returning raw Axios responses from feature APIs — always return typed `data`.
