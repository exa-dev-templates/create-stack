---
title: React 19 Template
description: Enterprise dashboard architecture, Axios interceptors, automated token refresh, Zustand state management, PrimeReact Lara Indigo, and Tailwind CSS v4
---

The `template-react` template is an enterprise-grade SaaS dashboard starter kit built on **React 19** and **Vite**, engineered for high rendering performance, domain-driven modularity (*feature-driven modules*), resilient authentication handling via Axios interceptors, and strict adherence to monorepo design and code quality gates.

---

## 🚀 Tech Stack & Core Specifications

| Component | Technology | Description & Version |
|---|---|---|
| **UI Framework** | React 19 | Concurrent features, modern hooks, compiler optimizations (`19.2+`) |
| **Build Tool & Bundler** | Vite 8 | Lightning-fast HMR, native ES module bundling (`8.1+`) |
| **Language & Compiler** | TypeScript 6 | Strict type-safety, path aliases (`@/*`), `tsc -b` (`~6.0`) |
| **Styling Engine** | Tailwind CSS v4 | Zero-config CSS build via `@tailwindcss/vite` (`4.3+`) |
| **Enterprise UI Kit** | PrimeReact 10 | DataTable, Dialog, Toast, Form Inputs, Button (`10.9+`) |
| **UI Theme** | Lara Indigo (`primereact/resources/themes/lara-light-indigo`) | Official PrimeReact 10 theme layered in `@layer primereact` + dark mode tokens |
| **State Management** | Zustand 5 | Atomic, zero-boilerplate store with isolated re-renders (`5.0+`) |
| **Client Routing** | React Router v7 | Nested layouts, data loaders, protected route wrappers (`7.18+`) |
| **HTTP Client** | Axios 1.21+ | Auto-refresh token on 401, concurrent request queue, global toast |
| **Form & Validation** | Zod 4 + `useForm` | Schema-driven validation (`4.6+`), dirty/blur UX, 5-backend error bridge |
| **Development Port** | `5173` | Default URL: [http://localhost:5173](http://localhost:5173) |

---

## 🌐 Enterprise HTTP Client (Axios & Token Refresh)

REST API communication is centralized in `src/api/client.ts`. This Axios client is engineered to manage JWT lifecycle transparently, including request queuing during active token rotation cycles.

```mermaid
flowchart TD
    Req["Client Request"] --> ReqInt["Request Interceptor\n(Inject Bearer Token from Cookie)"]
    ReqInt --> Backend["Backend API Gateway"]
    
    Backend -->|2xx Success| Res200["Response Interceptor\n(Deliver JSON Data)"]
    Backend -->|401 Unauthorized| Detect401{"Is Token Expired?"}
    
    Detect401 -->|Yes, Refresh Pending| CallRefresh["POST /auth/refresh\n(via isolated refreshClient)"]
    Detect401 -->|Refresh In-Flight| QueueReq["Queue in failedQueue[]\n(Awaiting New Token)"]
    
    CallRefresh -->|Refresh Succeeded| UpdateCookie["Update Cookie 'access_token'\n& Flush failedQueue[]"]
    UpdateCookie --> RetryReq["Automatically Replay Original Requests"]
    
    CallRefresh -->|Refresh Failed| ExpireSession["Purge Cookie, Fire 'auth:session-expired'\n& Display Session Expired Toast"]
```

### 1. Client Setup & Base Configuration

Configured with `withCredentials: true` for secure cookie transmission (*HTTP-only refresh token*):

```typescript title="src/api/client.ts"
import axios, { AxiosInstance } from 'axios';

const BASE_URL =
  import.meta.env.VITE_API_BASE_URL ||
  import.meta.env.VITE_API_URL ||
  'http://localhost:3000';

export const api: AxiosInstance = axios.create({
  baseURL: BASE_URL,
  timeout: 15000,
  withCredentials: true,
  headers: {
    Accept: 'application/json',
    'Content-Type': 'application/json',
  },
});

// Dedicated unintercepted client for refresh requests to prevent recursion
const refreshClient: AxiosInstance = axios.create({
  baseURL: BASE_URL,
  timeout: 10000,
  withCredentials: true,
  headers: {
    Accept: 'application/json',
    'Content-Type': 'application/json',
  },
});
```

### 2. Request Interceptor: Bearer Token Injection

Every outgoing request automatically attaches the browser access token cookie if the `Authorization` header is not explicitly present:

```typescript title="src/api/client.ts"
api.interceptors.request.use(
  (config) => {
    if (!config.headers.Authorization) {
      const accessToken = getCookie('access_token');
      if (accessToken) {
        config.headers.Authorization = `Bearer ${accessToken}`;
      }
    }
    return config;
  },
  (error) => Promise.reject(error)
);
```

### 3. Response Interceptor: 401 Queue & Auto-Refresh

Upon receiving an HTTP `401 Unauthorized` response, the interceptor locks the refresh cycle, appends incoming parallel requests to `failedQueue`, requests a new access token from `/auth/refresh`, and transparently replays all pending calls:

```typescript title="src/api/client.ts"
let isRefreshing = false;
let failedQueue: Array<{ resolve: (token: string | null) => void; reject: (err: unknown) => void }> = [];

const processQueue = (error: unknown, token: string | null = null) => {
  failedQueue.forEach((prom) => (error ? prom.reject(error) : prom.resolve(token)));
  failedQueue = [];
};

api.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const originalRequest = error.config as CustomAxiosRequestConfig | undefined;
    if (!originalRequest) return Promise.reject(error);

    const is401 = error.response?.status === 401;
    const isAuthEndpoint = originalRequest.url?.includes('/auth/refresh') || originalRequest.url?.includes('/auth/login');

    if (!is401 || originalRequest._retry || isAuthEndpoint) {
      return Promise.reject(error);
    }

    if (isRefreshing) {
      return new Promise<string | null>((resolve, reject) => {
        failedQueue.push({ resolve, reject });
      })
        .then((token) => {
          if (token && originalRequest.headers) {
            originalRequest.headers.Authorization = `Bearer ${token}`;
          }
          return api(originalRequest);
        })
        .catch((err) => Promise.reject(err));
    }

    originalRequest._retry = true;
    isRefreshing = true;

    try {
      const refreshResponse = await refreshClient.post('/auth/refresh');
      const newAccessToken = refreshResponse.data?.data?.tokens?.accessToken || getCookie('access_token');

      if (newAccessToken) {
        setCookie('access_token', newAccessToken);
        api.defaults.headers.common.Authorization = `Bearer ${newAccessToken}`;
        if (originalRequest.headers) {
          originalRequest.headers.Authorization = `Bearer ${newAccessToken}`;
        }
      }

      processQueue(null, newAccessToken);
      return api(originalRequest);
    } catch (refreshError) {
      processQueue(refreshError, null);
      removeCookie('access_token');
      window.dispatchEvent(new CustomEvent('auth:session-expired', { detail: refreshError }));
      return Promise.reject(refreshError);
    } finally {
      isRefreshing = false;
    }
  }
);
```

### 4. Global Toast Bridge & Error Handling

To avoid redundant UI toast boilerplate across API calls, the Axios interceptor dispatches a window event `api:toast` upon network disconnects or 4xx/5xx HTTP errors:

- **HTTP 429 Rate Limit Handling**: When rate limits are breached, the interceptor parses the `Retry-After` header from the response and surfaces a warning toast: `"Too many requests. Please try again after <seconds> seconds."` with the semantic code `RATE_LIMIT_EXCEEDED`.
- **Network / Offline Detection**: Triggers a `Network Error` toast when the client device is offline or the server is unreachable.
- **The `skipToast` Option**: For requests requiring custom inline error handling without global notifications, pass `{ skipToast: true }`:
  ```typescript
  await apiClient.get('/users/check-email', { skipToast: true });
  ```

```typescript title="src/utils/toast.ts"
export interface ApiToastDetail {
  severity?: 'success' | 'info' | 'warn' | 'error';
  summary?: string;
  detail: string;
  life?: number;
}

export function dispatchToast(detail: ApiToastDetail): void {
  if (typeof window !== 'undefined') {
    window.dispatchEvent(new CustomEvent<ApiToastDetail>('api:toast', { detail }));
  }
}
```

### 5. Idempotency Key Injection & Resilience (useIdempotencyKey)

In compliance with IETF `draft-ietf-httpapi-idempotency-key-header` and the [Idempotency Protection](/en/standards/idempotency) standard, the React template provides native **Web Crypto API** idempotency utilities (Zero-Bloat, zero external packages) along with the `useIdempotencyKey` lifecycle hook:

- **Axios `idempotencyKey` Option**: The request interceptor intercepts `idempotencyKey: true` (auto-generates UUID v4) or `idempotencyKey: 'custom-key'` and sets both `Idempotency-Key` and `X-Idempotency-Key` headers.
- **Convenience Methods**: Provides `api.idempotent.post()`, `api.idempotent.put()`, and `api.idempotent.patch()`.
- **Browser Refresh (F5) Resilience**: When configured with a `scope` (e.g. `'checkout-order'`), keys persist in `sessionStorage` with a 30-minute TTL, ensuring accidental page reloads do not trigger duplicate mutations.
- **Timeout & Retry Safety**: If network drops or timeouts occur, the active key is retained for subsequent retry clicks. The key only rotates (`refreshKey()`) upon a successful 2xx HTTP response.

```tsx title="Example useIdempotencyKey + useAsyncAction in a Checkout Component"
import React from 'react';
import api from '@/api/client';
import { AppButton } from '@/components';
import { useAsyncAction, useIdempotencyKey } from '@/hooks';

export const CheckoutForm: React.FC = () => {
  const { key, execute } = useIdempotencyKey({ scope: 'checkout-order' });
  const { isLoading, execute: handleCheckout } = useAsyncAction(async () => {
    // execute() retains key on failure/timeout, and rotates key upon 2xx success
    await execute(async (activeKey) => {
      return await api.post(
        '/api/v1/orders',
        { items: [{ id: 'item-1', qty: 2 }] },
        { idempotencyKey: activeKey },
      );
    });
  });

  return (
    <div className="p-4 border rounded">
      <p className="text-xs text-gray-500 mb-2">Active Key: {key}</p>
      <AppButton
        label="Pay Now"
        loadingLabel="Processing..."
        icon="pi pi-check"
        loading={isLoading}
        onClick={() => void handleCheckout()}
      />
    </div>
  );
};
```

---

## ⚡ Global State Management

The application leverages **Zustand 5** for lightweight centralized state with zero boilerplate and isolated re-rendering characteristics.

### 1. Store Definition (Zustand / Pinia)

```typescript title="src/modules/auth/stores/authStore.ts"
import { create } from 'zustand';
import type { User } from '@/modules/users';
import { removeCookie } from '@/utils';
import type { AuthState } from '../types';

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,

  login: (userData: User) => {
    set({ user: userData, isAuthenticated: true });
  },

  logout: () => {
    removeCookie('access_token');
    set({ user: null, isAuthenticated: false });
  },
}));
```

### 2. Store Consumption in Components

React components subscribe to specific slices of state to eliminate unnecessary parent-child cascading updates:

```tsx title="src/components/layout/Header.tsx"
import React from 'react';
import { useAuthStore } from '@/modules/auth';

export const Header = () => {
  const user = useAuthStore((state) => state.user);
  const logout = useAuthStore((state) => state.logout);

  return (
    <header className="flex items-center justify-between p-4 border-b border-slate-200 dark:border-slate-800">
      <span className="text-sm font-medium">Logged in as: {user?.name || 'Guest'}</span>
      <button onClick={logout} className="text-sm text-red-500 hover:underline">
        Sign Out
      </button>
    </header>
  );
};
```

---

## 🧭 Declarative Routing & Layout Modules

### 1. Router Configuration & Nested Layouts

Configured with `createBrowserRouter` from **React Router v7** using nested layout hierarchies:

```tsx title="src/main.tsx"
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import App from './App.tsx';
import AuthLayout from './layouts/AuthLayout.tsx';
import DashboardLayout from './layouts/DashboardLayout.tsx';
import { LoginPage } from './modules/auth';
import { DashboardPage } from './modules/dashboard';
import { UsersPage } from './modules/users';
import NotFound from './pages/NotFound.tsx';

const router = createBrowserRouter([
  {
    path: '/',
    element: <App />,
    children: [
      {
        path: '/',
        element: <DashboardLayout />,
        children: [
          { index: true, element: <DashboardPage /> },
          { path: 'users', element: <UsersPage /> }
        ]
      },
      {
        path: 'auth',
        element: <AuthLayout />,
        children: [
          { path: 'login', element: <LoginPage /> }
        ]
      },
      {
        path: '*',
        element: <NotFound />
      }
    ]
  }
]);
```

### 2. Feature-Driven Module Structure

All feature domains are encapsulated under `src/modules/<feature-name>/`:

```text
src/modules/users/
├── api/
│   └── usersApi.ts       # Domain-scoped Axios methods
├── components/
│   └── UserAvatar.tsx    # User UI widgets
├── pages/
│   └── UsersPage.tsx     # View route endpoint
├── types/
│   └── index.ts          # TypeScript entities
└── index.ts              # Public module barrel export
```

Example module API client using the enterprise Axios wrapper:

```typescript title="src/modules/users/api/usersApi.ts"
import { apiClient } from '@/api/client';
import type { PaginatedResponse } from '@/types';
import type { User } from '../types';

export const usersApi = {
  getAll: (page = 1, pageSize = 10) =>
    apiClient.get<PaginatedResponse<User>>(`/users?page=${page}&pageSize=${pageSize}`),

  getById: (id: string) =>
    apiClient.get<User>(`/users/${id}`),

  create: (data: Omit<User, 'id'>) =>
    apiClient.post<User>('/users', data),

  update: (id: string, data: Partial<User>) =>
    apiClient.put<User>(`/users/${id}`, data),

  delete: (id: string) =>
    apiClient.delete<void>(`/users/${id}`)
};
```

---

## 🎨 UI System: PrimeUI & Tailwind CSS v4

### 1. Lara Indigo Theme & Tailwind v4 CSS Layer Order

PrimeReact 10 loads the official **`lara-light-indigo`** stylesheet (`primereact/resources/themes/lara-light-indigo/theme.css`), whose component rules live inside `@layer primereact`. The cascade layer order is declared upfront in `src/index.css` so Tailwind Preflight (`@layer base`) never resets PrimeReact components while Tailwind utilities (`@layer utilities`) retain highest precedence:

```css title="src/index.css"
@layer properties, theme, base, primereact, components, utilities;
@import "tailwindcss";
@import "primereact/resources/themes/lara-light-indigo/theme.css";
@custom-variant dark (&:where(.dark, .dark *));
```

```tsx title="src/main.tsx"
import 'primeicons/primeicons.css';
import './index.css';

import { PrimeReactProvider } from 'primereact/api';

<PrimeReactProvider value={{ ripple: true }}>
  <RouterProvider router={router} />
</PrimeReactProvider>
```

### 2. Dark Mode & `color-scheme` Sync

Dark mode is initialized at the root (`App.tsx`) via `useDarkMode` with a theme toggle in `TopNav.tsx`. Toggling `.dark` on `<html>` coordinates Tailwind v4's `@custom-variant dark`, PrimeReact dark surface overrides inside `@layer primereact`, system `prefers-color-scheme` listeners, and native browser `color-scheme`.

### 3. PrimeReact-First Component Policy

Always reach for official **PrimeReact 10** components (`InputText`, `IconField` + `InputIcon`, `Checkbox`, `Dropdown`, `Calendar`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `TabView`, `Menu`, `Skeleton`, `Toast`) and `AppButton` (`@/components`) instead of hand-rolling raw HTML + Tailwind controls. Use Tailwind CSS v4 for layout, responsive grids, spacing, typography, and visual overrides.

---

## 🛡️ Loading Patterns: Skeleton Loaders vs Action Buttons

Adhering strictly to monorepo loading guidelines (`frontend-loading.md`):

### 1. Mandatory Skeleton Loaders for Async Data

❌ **STRICTLY FORBIDDEN**: Using circular spinners ("loading muter") for page transitions, `DataTable` loading, cards, or user lists.
✅ **MANDATORY SKELETON**: All asynchronous data fetching states must render geometrically proportional **Skeleton** placeholders:

```tsx title="DataTable Skeleton Loader"
import React from 'react';
import { DataTable } from 'primereact/datatable';
import { Column } from 'primereact/column';
import { Skeleton } from 'primereact/skeleton';

export const UserTableSkeleton = () => {
  const dummyRows = Array.from({ length: 5 }, (_, i) => ({ id: String(i) }));

  return (
    <DataTable value={dummyRows} className="p-datatable-sm">
      <Column header="Name" body={() => <Skeleton width="70%" height="1.25rem" />} />
      <Column header="Email" body={() => <Skeleton width="90%" height="1.25rem" />} />
      <Column header="Role" body={() => <Skeleton width="40%" height="1.25rem" />} />
      <Column header="Actions" body={() => <Skeleton shape="circle" size="2rem" />} />
    </DataTable>
  );
};
```

### 2. Interactive Button Spinners (`AppButton` + `useAsyncAction`)

✅ Circular spinners are permitted **EXCLUSIVELY** inside `AppButton` (`@/components`) while processing an interactive user mutation (Form submit, Save, Delete). `AppButton` automatically combines `disabled = Boolean(disabled || loading)`, sets `aria-busy`, and blocks `onClick` while loading. Pair non-form action buttons with `useAsyncAction` for a synchronous in-flight ref lock:

```tsx title="AppButton + useAsyncAction Example"
import { AppButton } from '@/components';
import { useAsyncAction } from '@/hooks';

export function SaveAction({ onSave }: { onSave: () => Promise<void> }) {
  const { isLoading, execute } = useAsyncAction(onSave);

  return (
    <AppButton
      label="Save Changes"
      loadingLabel="Saving..."
      icon="pi pi-check"
      loading={isLoading}
      className="bg-indigo-600 hover:bg-indigo-700 border-none"
      onClick={() => void execute()}
    />
  );
}
```

---

## ⚡ Real-Time Streaming: `useWebSocket` & `useSSE` Hooks

The React template provides production-ready native real-time hooks located in `src/hooks/` with zero third-party dependencies (100% *Zero-Bloat* and *Native-First* per Monorepo Rule E), optimized for **React 19** (React Compiler compatible) and **Next.js** (SSR-safe):

- **`useWebSocket<TIn, TOut>`**: Full-duplex WebSocket hook featuring automatic exponential backoff reconnection with jitter, heartbeat keep-alive (ping/pong) watchdog, automatic JSON parsing, and unmount lifecycle cleanup.
- **`useSSE<T>`**: Reactive Server-Sent Events hook supporting HTTP-only cookie authentication (`withCredentials: true`), custom event channels, SSR-safe window guards, and type-safe payload inference.

### 1. `useWebSocket` Usage Example

```tsx title="src/modules/orders/pages/LiveOrdersPage.tsx"
import React from 'react';
import { useWebSocket } from '@/hooks';

interface OrderEvent {
  orderId: string;
  amount: number;
  status: 'PENDING' | 'CONFIRMED' | 'DELIVERED';
}

export const LiveOrdersPage: React.FC = () => {
  const { status, isConnected, data, send } = useWebSocket<OrderEvent>('ws://localhost:3000/api/v1/orders/ws', {
    heartbeat: {
      interval: 30000,
      pongTimeout: 5000,
      message: { type: 'ping' },
    },
    autoReconnect: {
      retries: 5,
      delay: 1000,
      maxDelay: 30000,
    },
    onMessage: (message) => {
      console.log('Incoming live order:', message);
    },
  });

  const sendSubscription = () => {
    send({ action: 'subscribe', topic: 'orders' });
  };

  return (
    <div className="p-4">
      <div className="flex items-center gap-2 mb-4">
        <span className={`inline-block w-3 h-3 rounded-full ${isConnected ? 'bg-green-500' : 'bg-red-500'}`} />
        <span>Status: {status}</span>
      </div>
      {data && (
        <div className="border p-4 rounded-lg bg-surface-50 dark:bg-surface-900">
          <p>Order ID: {data.orderId}</p>
          <p>Total: ${data.amount}</p>
          <p>Status: {data.status}</p>
        </div>
      )}
    </div>
  );
};
```

### 2. `useSSE` Usage Example

```tsx title="src/modules/notifications/components/LiveNotificationFeed.tsx"
import React from 'react';
import { useSSE } from '@/hooks';

interface NotificationPayload {
  id: string;
  title: string;
  timestamp: string;
}

export const LiveNotificationFeed: React.FC = () => {
  const { status, isConnected, data } = useSSE<NotificationPayload>('http://localhost:3000/api/v1/notifications/stream', {
    withCredentials: true,
    events: ['order_status', 'system_alert'],
    onMessage: (payload, event) => {
      console.log(`Received SSE event [${event.type}]:`, payload);
    },
  });

  return (
    <div className="notification-stream">
      {isConnected ? (
        <span className="text-xs text-green-600 font-medium">● Streaming Connected</span>
      ) : (
        <span className="text-xs text-muted-color">Connecting... ({status})</span>
      )}
      {data && <p className="mt-2 text-sm">{data.title}</p>}
    </div>
  );
};
```

---

## 📝 Form Validation (`Zod v4` + `useForm`)

The React template pairs **Zod v4** with the `useForm` hook (`@/hooks/useForm`), shared validation utilities (`@/utils/validation`), and WCAG-accessible form primitives (`FormField`, `PasswordInput`, `FormAlertBanner` from `@/components`). Full reference implementations live in `LoginPage`, `RegisterPage` (`/auth/register`), and `CreateUserDialog` (`UsersPage`).

```mermaid
flowchart TD
    Edit["User types in Input"] --> SetVal["form.setValue()\n(Marks dirty + clears submitError)"]
    SetVal --> Blur{"User blurs field?"}
    Blur -->|Yes, if dirty| ValField["Validate field via Zod v4\n& mark touched"]
    ValField -->|Invalid| ShowErr["Render error + aria-invalid\n(Clears live on valid keystroke)"]
    Edit --> Submit["User clicks Submit (noValidate)"]
    Submit --> ValAll{"Full Schema Validation"}
    ValAll -->|Fails| FocusFirst["Expose all errors\n& focusFirstInvalidField()"]
    ValAll -->|Passes| RunSubmit["Execute onSubmit(validatedData)\n(isSubmitting = true)"]
    RunSubmit -->|API 4xx / 422 / 409| Bridge["extractApiError()\n(Normalize Express/FastAPI/Go/Java/Rust)"]
    Bridge --> MapErr["Populate fieldErrors + submitError\n(FormAlertBanner)"]
```

### 1. `Zod v4` Schemas & Reusable Rules (`src/utils/validation.ts`)

Instead of duplicating regexes across modules, `@/utils/validation` exposes a centralized `rules` builder powered by non-deprecated Zod v4 top-level validators (`z.email()`, `z.url()`) and password strength helpers:

- **`rules.requiredString(label, { min, max })`**: Required string with automatic `.trim()`.
- **`rules.email(label)`**: Non-empty email validation pipeline.
- **`rules.strongPassword(label, { min, max })`**: Enforces 8–72 chars, uppercase, lowercase, number, and special character (`[!@#$%^&*(),.?":{}|<>]`).
- **`rules.url(label)`**: Full URL validation including protocol.
- **`getPasswordChecklist(password)`**: Evaluates all 5 password criteria live to drive accessible requirement checklists (`RegisterPage`).

```typescript title="src/modules/auth/schemas/authSchema.ts"
import { z } from 'zod';
import { rules } from '@/utils/validation';

export const loginSchema = z.object({
  email: rules.email('Email'),
  password: z.string().min(1, 'Password is required'),
  rememberMe: z.boolean(),
});

export type LoginFormValues = z.output<typeof loginSchema>;

export const registerSchema = z
  .object({
    name: rules.requiredString('Full name', { min: 2, max: 100 }),
    email: rules.email('Email'),
    password: rules.strongPassword('Password'),
    confirmPassword: z.string().min(1, 'Please confirm your password'),
    acceptTerms: z.boolean().refine((checked) => checked, {
      message: 'You must accept the terms and privacy policy',
    }),
  })
  .refine((data) => data.password === data.confirmPassword, {
    path: ['confirmPassword'],
    message: 'Passwords do not match',
  });
```

### 2. `useForm` Hook: State, Actions & Modern UX Timing

The `useForm` hook (`src/hooks/useForm.ts`) orchestrates form state and validation cleanly without third-party form bloat (*Zero-Bloat* per Monorepo Rule E):

| Property / Method | Type & Purpose |
|---|---|
| `values` / `errors` / `touched` | Current form state, field error map (`FieldErrors`), and touched flags |
| `isDirty` / `isSubmitting` / `submitCount` | Dirty state flag, submission loading indicator, and submit attempt counter |
| `submitError` / `setSubmitError` | Form-level global error banner message (e.g., `INVALID_CREDENTIALS`) |
| `setValue(field, value)` | Updates field value, marks `dirty`, clears `submitError`, and re-validates live if errors are active |
| `handleBlur(field)` | Triggers validation **only if field is already `dirty` or form was submitted** (*Dirty + Blur then Input* UX) |
| `setFieldError` / `setErrors` / `validateForm` | Programmatic error assignment and full validation with `focusFirstInvalidField` |
| `handleSubmit(event)` | Guards against concurrent in-flight submits via `isSubmittingRef`, validates full schema -> focuses first invalid input on failure, or runs `onSubmit` |
| `reset(nextValues?)` | Resets `values`, `dirty`, `touched`, and `errors` back to initial state (e.g. closing modals) |

> **Modern UX Timing (*Dirty + Blur then Input*)**: Users are never nagged with premature error states when tabbing through untouched fields. Once a field is edited and blurred—or once Submit is pressed—errors appear and clear live on subsequent corrective keystrokes.

### 3. Accessible Form Controls (`@/components/form`) & ARIA Helpers

Three WCAG 2.1 AA compliant form primitives live under `src/components/form/`:

- **`FormField`**: Renders `<label htmlFor={id}>`, required indicator (`aria-hidden="true"`), optional hint (`#${id}-hint`), and error message (`#${id}-error`) with an icon (`pi pi-exclamation-circle`) plus `<span className="sr-only">Error: </span>`.
- **`PasswordInput`**: Wraps PrimeReact `InputText` with a keyboard-accessible show/hide toggle (`aria-pressed`, `aria-label="Show password"` / `"Hide password"`, `type="button"`), `autoComplete`, and `enterKeyHint`.
- **`FormAlertBanner`**: Accessible form-level banner (`role="alert"`, `aria-live="polite"`) displaying `form.submitError`.
- **`buildAriaDescribedBy(fieldId, { hasHint, hasError })`**: Dynamically includes `${id}-error` in `aria-describedby` **only** while an error is actively shown.

### 4. Unified 5-Backend Error Bridge (`extractApiError`)

Whenever `onSubmit` rejects with an `AxiosError` (HTTP 400, 422 `VALIDATION_ERROR`, or 409 `CONFLICT`), `useForm` automatically passes the error to `extractApiError(error)` to normalize validation payloads across all 5 monorepo backends:

| Backend Template | Server Error Payload Shape | Automatic Frontend Mapping |
|---|---|---|
| **Express (`Zod`)** | `data.errors` array or conflict `{ field }` | Mapped onto `form.errors[field]` |
| **FastAPI (`Pydantic`)** | Pydantic validation list inside `data` | Mapped onto `form.errors[field]` |
| **Go (`validator/v10`)** | PascalCase struct list (`Email`, `Password`) | Normalized to camelCase (`email`, `password`) in `form.errors` |
| **Java (`Spring Boot`)** | `{ field: message }` map inside `data` | Mapped directly onto `form.errors[field]` |
| **Rust (`Axum`)** | Issue list or `errors` map | Mapped onto `form.errors[field]` |

Non-field errors (e.g. `401 Unauthorized` / `INVALID_CREDENTIALS`) automatically populate `form.submitError` for `FormAlertBanner`.

### 5. Complete Implementation Example (`LoginPage.tsx`)

```tsx title="src/modules/auth/pages/LoginPage.tsx"
import { InputText } from 'primereact/inputtext';
import { AppButton, FormAlertBanner, FormField, PasswordInput } from '@/components';
import { useForm, useIdempotencyKey } from '@/hooks';
import { buildAriaDescribedBy } from '@/utils';
import { authApi } from '../api/authApi';
import type { LoginFormValues } from '../schemas/authSchema';
import { loginSchema } from '../schemas/authSchema';

export default function LoginPage() {
  const { key: idempotencyKey, refreshKey } = useIdempotencyKey('auth-login');

  const form = useForm<LoginFormValues, typeof loginSchema>({
    schema: loginSchema,
    initialValues: { email: '', password: '', rememberMe: false },
    onSubmit: async (values) => {
      await authApi.login(values, { idempotencyKey });
      refreshKey();
    },
  });

  const emailError = form.errors.email;
  const passwordError = form.errors.password;

  return (
    <form onSubmit={form.handleSubmit} noValidate className="space-y-5">
      <FormAlertBanner message={form.submitError} />

      <FormField id="login-email" label="Email" error={emailError} required>
        <InputText
          id="login-email"
          name="email"
          type="email"
          autoComplete="username"
          value={form.values.email}
          onChange={(e) => form.setValue('email', e.target.value)}
          onBlur={() => form.handleBlur('email')}
          invalid={Boolean(emailError)}
          aria-invalid={emailError ? 'true' : 'false'}
          aria-describedby={buildAriaDescribedBy('login-email', { hasError: Boolean(emailError) })}
          className="w-full"
        />
      </FormField>

      <FormField id="login-password" label="Password" error={passwordError} required>
        <PasswordInput
          id="login-password"
          name="password"
          value={form.values.password}
          onChange={(val) => form.setValue('password', val)}
          onBlur={() => form.handleBlur('password')}
          invalid={Boolean(passwordError)}
          ariaDescribedBy={buildAriaDescribedBy('login-password', { hasError: Boolean(passwordError) })}
          required
        />
      </FormField>

      <AppButton
        type="submit"
        label="Sign in"
        loadingLabel="Signing in..."
        loading={form.isSubmitting}
        className="w-full"
      />
    </form>
  );
}
```

---

## ⚙️ Environment Variables & Configuration

```ini title=".env"
# REST API Gateway Endpoint
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ Development Commands & Quality Gates

```bash title="Terminal"
cd template-react

# Install dependencies
npm install

# Run preflight security checks & launch local dev server (port 5173)
npm run dev

# Run TypeScript typecheck (tsc -b)
npm run typecheck

# Run unit tests (Zod validation, useForm, idempotency, real-time hooks)
npm test

# Run ESLint with auto-fix
npm run lint

# Format code with Prettier
npm run format

# Run standalone preflight security audit (npm audit + typecheck)
npm run preflight

# Build optimized production bundle
npm run build

# Preview production build locally
npm run preview
```
