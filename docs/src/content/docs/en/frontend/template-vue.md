---
title: Vue 3 Template
description: Enterprise dashboard architecture, SFC <script setup lang="ts">, Axios interceptors, Pinia setup stores, PrimeVue Aura, and Tailwind CSS v4
---

The `template-vue` template is an enterprise-grade SaaS dashboard starter kit built on **Vue 3** and **Vite**, engineered for high reactivity performance via Single File Components (`<script setup lang="ts">`), domain-driven modularity (*feature-driven modules*), resilient authentication handling via Axios interceptors, and seamless integration with PrimeVue Aura and Tailwind CSS v4.

---

## 🚀 Tech Stack & Core Specifications

| Component | Technology | Description & Version |
|---|---|---|
| **UI Framework** | Vue 3 | Reactivity engine, `<script setup lang="ts">`, SFC compiler (`3.5+`) |
| **Build Tool & Bundler** | Vite 8 | Lightning-fast HMR, `vite-plugin-vue-devtools` (`8.1+`) |
| **Language & Compiler** | TypeScript 6 | Strict type-safety, path aliases (`@/*`), `vue-tsc -b` (`~6.0`) |
| **Styling Engine** | Tailwind CSS v4 | Zero-config CSS build via `@tailwindcss/vite` (`4.3+`) |
| **Enterprise UI Kit** | PrimeVue 4 | DataTable, Dialog, Toast, Form Inputs, Button (`4.5+`) |
| **UI Theme Preset** | Aura (`@primeuix/themes`) | Modern minimalist enterprise design with CSS cascade layers |
| **State Management** | Pinia 3 | Composable setup stores (`defineStore`), zero mutation boilerplate (`3.0+`) |
| **Client Routing** | Vue Router 5 | Nested layouts, dynamic imports, navigation guards (`5.1+`) |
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

In compliance with IETF `draft-ietf-httpapi-idempotency-key-header` and the [Idempotency Protection](/en/standards/idempotency) standard, the Vue template provides native **Web Crypto API** idempotency utilities (Zero-Bloat, zero external packages) along with the `useIdempotencyKey` lifecycle composable:

- **Axios `idempotencyKey` Option**: The request interceptor intercepts `idempotencyKey: true` (auto-generates UUID v4) or `idempotencyKey: 'custom-key'` and sets both `Idempotency-Key` and `X-Idempotency-Key` headers.
- **Convenience Methods**: Provides `api.idempotent.post()`, `api.idempotent.put()`, and `api.idempotent.patch()`.
- **Browser Refresh (F5) Resilience**: When configured with a `scope` (e.g. `'checkout-order'`), keys persist in `sessionStorage` with a 30-minute TTL, ensuring accidental page reloads do not trigger duplicate mutations.
- **Timeout & Retry Safety**: If network drops or timeouts occur, the active key is retained for subsequent retry clicks. The key only rotates (`refreshKey()`) upon a successful 2xx HTTP response.

```vue title="Example useIdempotencyKey + useAsyncAction in a Checkout Component"
<script setup lang="ts">
import api from '@/api/client';
import { AppButton } from '@/components';
import { useAsyncAction, useIdempotencyKey } from '@/composables';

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
</script>

<template>
  <div class="p-4 border rounded">
    <p class="text-xs text-gray-500 mb-2">Active Key: {{ key }}</p>
    <AppButton
      label="Pay Now"
      loading-label="Processing..."
      icon="pi pi-check"
      :loading="isLoading"
      @click="handleCheckout"
    />
  </div>
</template>
```

---

## ⚡ Global State Management

The application leverages **Pinia 3** with the **Setup Stores** pattern (Composition API via `defineStore`), providing strict type inference and clean modular logic.

### 1. Store Definition (Zustand / Pinia)

```typescript title="src/modules/auth/stores/authStore.ts"
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';
import type { User } from '@/modules/users';
import { removeCookie } from '@/utils';

export const useAuthStore = defineStore('auth', () => {
  const user = ref<User | null>(null);
  const isAuthenticated = computed(() => !!user.value);

  function login(userData: User) {
    user.value = userData;
  }

  function logout() {
    removeCookie('access_token');
    user.value = null;
  }

  return { user, isAuthenticated, login, logout };
});
```

### 2. Store Consumption in Components

Vue components access stores directly within `<script setup lang="ts">` with native reactivity:

```vue title="src/components/layout/Header.vue"
<script setup lang="ts">
import { useAuthStore } from '@/modules/auth';

const authStore = useAuthStore();
</script>

<template>
  <header class="flex items-center justify-between p-4 border-b border-slate-200 dark:border-slate-800">
    <span class="text-sm font-medium">Logged in as: {{ authStore.user?.name || 'Guest' }}</span>
    <button @click="authStore.logout" class="text-sm text-red-500 hover:underline">
      Sign Out
    </button>
  </header>
</template>
```

---

## 🧭 Declarative Routing & Layout Modules

### 1. Router Configuration & Nested Layouts

Configured with `createRouter` from **Vue Router 5** using nested layout hierarchies and dynamic component imports:

```typescript title="src/router/index.ts"
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      component: () => import('@/layouts/DashboardLayout.vue'),
      children: [
        {
          path: '',
          name: 'Dashboard',
          component: () => import('@/modules/dashboard/pages/DashboardPage.vue')
        },
        {
          path: 'users',
          name: 'Users',
          component: () => import('@/modules/users/pages/UsersPage.vue')
        }
      ]
    },
    {
      path: '/auth',
      component: () => import('@/layouts/AuthLayout.vue'),
      children: [
        {
          path: 'login',
          name: 'Login',
          component: () => import('@/modules/auth/pages/LoginPage.vue')
        }
      ]
    },
    {
      path: '/:pathMatch(.*)*',
      name: 'NotFound',
      component: () => import('@/pages/NotFound.vue')
    }
  ]
});

export default router;
```

### 2. Feature-Driven Module Structure

All feature domains are encapsulated under `src/modules/<feature-name>/`:

```text
src/modules/users/
├── api/
│   └── usersApi.ts       # Domain-scoped Axios methods
├── components/
│   └── UserAvatar.vue    # User UI widgets
├── pages/
│   └── UsersPage.vue     # View route endpoint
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

### 1. Aura Indigo Preset & Tailwind v4 CSS Layer Order

PrimeVue 4 integrates the modern **Aura** preset from `@primeuix/themes` customized to an **Indigo** primary palette via `definePreset`. Cascade layer ordering is aligned with Tailwind CSS v4 (`properties, theme, base, primevue, components, utilities`) in both `src/main.ts` and `src/style.css` so Tailwind Preflight (`@layer base`) never resets PrimeVue components while Tailwind utilities (`@layer utilities`) retain highest precedence:

```typescript title="src/main.ts"
import { definePreset } from '@primeuix/themes';
import Aura from '@primeuix/themes/aura';
import PrimeVue from 'primevue/config';
import ToastService from 'primevue/toastservice';

const appThemePreset = definePreset(Aura, {
  semantic: {
    primary: {
      50: '{indigo.50}',
      100: '{indigo.100}',
      200: '{indigo.200}',
      300: '{indigo.300}',
      400: '{indigo.400}',
      500: '{indigo.500}',
      600: '{indigo.600}',
      700: '{indigo.700}',
      800: '{indigo.800}',
      900: '{indigo.900}',
      950: '{indigo.950}',
    },
  },
});

app.use(PrimeVue, {
  theme: {
    preset: appThemePreset,
    options: {
      darkModeSelector: '.dark',
      cssLayer: {
        name: 'primevue',
        order: 'properties, theme, base, primevue, components, utilities',
      },
    },
  },
});
app.use(ToastService);
```

```css title="src/style.css"
@layer properties, theme, base, primevue, components, utilities;
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

### 2. Dark Mode & `color-scheme` Sync

Dark mode is initialized at the root (`App.vue`) via `useDarkMode` with a theme toggle in `TopNav.vue`. Toggling `.dark` on `<html>` coordinates Tailwind v4's `@custom-variant dark`, PrimeVue's `darkModeSelector: '.dark'`, system `prefers-color-scheme` listeners, and native browser `color-scheme`.

### 3. PrimeVue-First Component Policy

Always reach for official **PrimeVue 4** components (`InputText`, `IconField` + `InputIcon`, `Checkbox`, `Select`, `DatePicker`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `Tabs`, `Menu`, `Skeleton`, `Toast`) and `AppButton` (`@/components`) instead of hand-rolling raw HTML + Tailwind controls. Use Tailwind CSS v4 for layout, responsive grids, spacing, typography, and visual overrides.

---

## 🛡️ Loading Patterns: Skeleton Loaders vs Action Buttons

Adhering strictly to monorepo loading guidelines (`frontend-loading.md`):

### 1. Mandatory Skeleton Loaders for Async Data

❌ **STRICTLY FORBIDDEN**: Using circular spinners ("loading muter") for page transitions, `DataTable` loading, cards, or user lists.
✅ **MANDATORY SKELETON**: All asynchronous data fetching states must render geometrically proportional **Skeleton** placeholders:

```vue title="DataTable Skeleton Loader"
<script setup lang="ts">
import Column from 'primevue/column';
import DataTable from 'primevue/datatable';
import Skeleton from 'primevue/skeleton';

const dummyRows = Array.from({ length: 5 }, (_, i) => ({ id: String(i) }));
</script>

<template>
  <DataTable :value="dummyRows" class="p-datatable-sm">
    <Column header="Name">
      <template #body><Skeleton width="70%" height="1.25rem" /></template>
    </Column>
    <Column header="Email">
      <template #body><Skeleton width="90%" height="1.25rem" /></template>
    </Column>
    <Column header="Role">
      <template #body><Skeleton width="40%" height="1.25rem" /></template>
    </Column>
    <Column header="Actions">
      <template #body><Skeleton shape="circle" size="2rem" /></template>
    </Column>
  </DataTable>
</template>
```

### 2. Interactive Button Spinners (`AppButton` + `useAsyncAction`)

✅ Circular spinners are permitted **EXCLUSIVELY** inside `AppButton` (`@/components`) while processing an interactive user mutation (Form submit, Save, Delete). `AppButton` automatically combines `disabled = Boolean(disabled || loading)`, sets `aria-busy`, and blocks `@click` while loading (preventing the PrimeVue 4 `mergeProps` override bug). Pair non-form action buttons with `useAsyncAction` for a synchronous in-flight lock:

```vue title="AppButton + useAsyncAction Example"
<script setup lang="ts">
import { AppButton } from '@/components';
import { useAsyncAction } from '@/composables';

const { isLoading, execute: handleSave } = useAsyncAction(async () => {
  // async mutation
});
</script>

<template>
  <AppButton
    label="Save Changes"
    loading-label="Saving..."
    icon="pi pi-check"
    :loading="isLoading"
    class="bg-indigo-600 hover:bg-indigo-700 border-none"
    @click="handleSave"
  />
</template>
```

---

## ⚡ Real-Time Streaming: `useWebSocket` & `useSSE` Composables

The Vue template provides production-ready native real-time composables located in `src/composables/` with zero third-party dependencies (100% *Zero-Bloat* and *Native-First* per Monorepo Rule E), fully compatible with **Vue 3** and **Nuxt 3/4**:

- **`useWebSocket<TIn, TOut>`**: Full-duplex WebSocket client featuring automatic exponential backoff reconnection with jitter, heartbeat keep-alive (ping/pong) watchdog, automatic JSON parsing, and unmount lifecycle cleanup.
- **`useSSE<T>`**: Reactive Server-Sent Events client supporting HTTP-only cookie authentication (`withCredentials: true`), custom event channels, SSR-safe window guards, and type-safe payload inference.

### 1. `useWebSocket` Usage Example

```vue title="src/modules/orders/pages/LiveOrdersPage.vue"
<script setup lang="ts">
import { useWebSocket } from '@/composables';

interface OrderEvent {
  orderId: string;
  amount: number;
  status: 'PENDING' | 'CONFIRMED' | 'DELIVERED';
}

const { status, isConnected, data, send, close } = useWebSocket<OrderEvent>('ws://localhost:3000/api/v1/orders/ws', {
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
</script>

<template>
  <div class="p-4">
    <div class="flex items-center gap-2 mb-4">
      <span class="inline-block w-3 h-3 rounded-full" :class="isConnected ? 'bg-green-500' : 'bg-red-500'" />
      <span>Status: {{ status }}</span>
    </div>
    <div v-if="data" class="border p-4 rounded-lg bg-surface-50 dark:bg-surface-900">
      <p>Order ID: {{ data.orderId }}</p>
      <p>Total: ${{ data.amount }}</p>
      <p>Status: {{ data.status }}</p>
    </div>
  </div>
</template>
```

### 2. `useSSE` Usage Example

```vue title="src/modules/notifications/components/LiveNotificationFeed.vue"
<script setup lang="ts">
import { useSSE } from '@/composables';

interface NotificationPayload {
  id: string;
  title: string;
  timestamp: string;
}

const { status, isConnected, data } = useSSE<NotificationPayload>('http://localhost:3000/api/v1/notifications/stream', {
  withCredentials: true, // Automatically includes HTTP-only session cookies
  events: ['order_status', 'system_alert'],
  onMessage: (payload, event) => {
    console.log(`Received SSE event [${event.type}]:`, payload);
  },
});
</script>

<template>
  <div class="notification-stream">
    <span v-if="isConnected" class="text-xs text-green-600 font-medium">● Streaming Connected</span>
    <span v-else class="text-xs text-muted-color">Connecting... ({{ status }})</span>
    <p v-if="data" class="mt-2 text-sm">{{ data.title }}</p>
  </div>
</template>
```

---

## 📝 Form Validation (`Zod v4` + `useForm`)

The Vue template pairs **Zod v4** with the reactive `useForm` composable (`@/composables/useForm`), shared validation utilities (`@/utils/validation`), and WCAG-accessible UI primitives (`FormField`, `PasswordInput`, `FormAlertBanner` from `@/components`). Complete examples live in `LoginPage`, `RegisterPage` (`/auth/register`), and `CreateUserDialog` (`UsersPage`).

```mermaid
flowchart TD
    Edit["User types (v-model)"] --> HandleIn["handleInput()\n(Marks dirty + clears submitError)"]
    HandleIn --> Blur{"User blurs field?"}
    Blur -->|Yes, if dirty| ValField["Validate field via Zod v4\n& mark touched"]
    ValField -->|Invalid| ShowErr["Render error + aria-invalid\n(Clears live on valid keystroke)"]
    Edit --> Submit["User clicks Submit (novalidate)"]
    Submit --> ValAll{"Full Schema Validation"}
    ValAll -->|Fails| FocusFirst["Expose all errors\n& focusFirstInvalidField()"]
    ValAll -->|Passes| RunSubmit["Execute onSubmit(validatedData)\n(isSubmitting = true)"]
    RunSubmit -->|API 4xx / 422 / 409| Bridge["extractApiError()\n(Normalize Express/FastAPI/Go/Java/Rust)"]
    Bridge --> MapErr["Populate reactive errors + submitError\n(FormAlertBanner)"]
```

### 1. `Zod v4` Schemas & Reusable Rules (`src/utils/validation.ts`)

Rather than duplicating regex rules across components, `@/utils/validation` provides a centralized `rules` builder using non-deprecated Zod v4 top-level validators (`z.email()`, `z.url()`) plus password checklist helpers:

- **`rules.requiredString(label, { min, max })`**: Required string with automatic `.trim()`.
- **`rules.email(label)`**: Non-empty email validation pipeline.
- **`rules.strongPassword(label, { min, max })`**: Enforces 8–72 chars, uppercase, lowercase, number, and special character (`[!@#$%^&*(),.?":{}|<>]`).
- **`rules.url(label)`**: Full URL validation including protocol.
- **`getPasswordChecklist(password)`**: Evaluates all 5 password criteria live to drive interactive checklists (`RegisterPage`).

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

### 2. `useForm` Composable: Reactivity & Modern UX Timing

The `useForm` composable (`src/composables/useForm.ts`) leverages Vue 3 `reactive()` and `ref()` primitives with zero external form library dependencies (*Zero-Bloat* per Monorepo Rule E):

| Property / Method | Type & Purpose |
|---|---|
| `values` / `errors` / `touched` | Reactive `values`, `errors` object, and `ComputedRef` `touched` map |
| `isDirty` / `isSubmitting` / `submitCount` | `ComputedRef<boolean>` `isDirty`, `Ref<boolean>` `isSubmitting`, and submit attempt count |
| `submitError` / `setSubmitError` | `Ref<string \| null>` for form-level server errors (e.g. `INVALID_CREDENTIALS`) |
| `handleInput(field)` / `setValue(field, val)` | Marks field `dirty`, clears `submitError`, and re-validates live if errors are shown |
| `handleBlur(field)` | Triggers validation **only if field is already `dirty` or form was submitted** (*Dirty + Blur then Input* UX) |
| `setFieldError` / `setErrors` / `validateForm` | Manual error control and explicit full validation with `focusFirstInvalidField` |
| `handleSubmit(event)` | Guards against concurrent in-flight submits, validates full schema -> focuses first invalid control on failure, or runs `onSubmit` |
| `reset(nextValues?)` | Resets `values`, `dirty`, `touched`, and `errors` back to initial values (ideal for closing dialogs) |

> **Modern UX Timing (*Dirty + Blur then Input*)**: Users are never distracted by premature errors merely from focusing and leaving an empty control. After editing and blurring—or submitting—errors surface cleanly and disappear as soon as corrected.

### 3. Accessible Form Controls (`@/components/form`) & ARIA Helpers

Three WCAG 2.1 AA compliant form primitives live under `src/components/form/`:

- **`FormField`**: Renders `<label :for="id">`, required asterisk (`aria-hidden="true"`), optional hint (`#${id}-hint`), and error message (`#${id}-error`) with an icon (`pi pi-exclamation-circle`) and `<span class="sr-only">Error: </span>`.
- **`PasswordInput`**: Wraps PrimeVue `InputText` with a keyboard-accessible show/hide toggle (`aria-pressed`, `aria-label="Show password"` / `"Hide password"`, `type="button"`), `autocomplete`, and `enterkeyhint`.
- **`FormAlertBanner`**: Form-level warning banner (`role="alert"`, `aria-live="polite"`) displaying `submitError`.
- **`buildAriaDescribedBy(fieldId, { hasHint, hasError })`**: Links `${id}-error` into `aria-describedby` **only** while an error is actively shown.

### 4. Unified 5-Backend Error Bridge (`extractApiError`)

When `onSubmit` rejects with an `AxiosError` (HTTP 400, 422 `VALIDATION_ERROR`, or 409 `CONFLICT`), `useForm` automatically runs `extractApiError(error)` to normalize validation payloads across all 5 monorepo backends:

| Backend Template | Server Error Payload Shape | Automatic Frontend Mapping |
|---|---|---|
| **Express (`Zod`)** | `data.errors` array or conflict `{ field }` | Mapped onto `errors[field]` |
| **FastAPI (`Pydantic`)** | Pydantic validation list inside `data` | Mapped onto `errors[field]` |
| **Go (`validator/v10`)** | PascalCase struct list (`Email`, `Password`) | Normalized to camelCase (`email`, `password`) in `errors` |
| **Java (`Spring Boot`)** | `{ field: message }` map inside `data` | Mapped directly onto `errors[field]` |
| **Rust (`Axum`)** | Issue list or `errors` map | Mapped onto `errors[field]` |

Non-field errors (e.g. `401 Unauthorized` / `INVALID_CREDENTIALS`) automatically populate `submitError.value` for `FormAlertBanner`.

### 5. Complete Implementation Example (`LoginPage.vue`)

```vue title="src/modules/auth/pages/LoginPage.vue"
<script setup lang="ts">
import InputText from 'primevue/inputtext';
import { AppButton, FormAlertBanner, FormField, PasswordInput } from '@/components';
import { useForm, useIdempotencyKey } from '@/composables';
import { buildAriaDescribedBy } from '@/utils';
import { authApi } from '../api/authApi';
import type { LoginFormValues } from '../schemas/authSchema';
import { loginSchema } from '../schemas/authSchema';

const { key: idempotencyKey, refreshKey } = useIdempotencyKey('auth-login');

const { values, errors, isSubmitting, submitError, handleInput, handleBlur, handleSubmit } =
  useForm<LoginFormValues, typeof loginSchema>({
    schema: loginSchema,
    initialValues: { email: '', password: '', rememberMe: false },
    onSubmit: async (payload) => {
      await authApi.login(payload, { idempotencyKey: idempotencyKey.value });
      refreshKey();
    },
  });
</script>

<template>
  <form novalidate class="space-y-5" @submit.prevent="handleSubmit($event)">
    <FormAlertBanner :message="submitError" />

    <FormField id="login-email" label="Email" :error="errors.email" required>
      <InputText
        id="login-email"
        v-model="values.email"
        name="email"
        type="email"
        autocomplete="username"
        :invalid="Boolean(errors.email)"
        :aria-invalid="errors.email ? 'true' : 'false'"
        :aria-describedby="buildAriaDescribedBy('login-email', { hasError: Boolean(errors.email) })"
        class="w-full"
        @update:model-value="handleInput('email')"
        @blur="handleBlur('email')"
      />
    </FormField>

    <FormField id="login-password" label="Password" :error="errors.password" required>
      <PasswordInput
        id="login-password"
        v-model="values.password"
        name="password"
        :invalid="Boolean(errors.password)"
        :aria-described-by="buildAriaDescribedBy('login-password', { hasError: Boolean(errors.password) })"
        required
        @update:model-value="handleInput('password')"
        @blur="handleBlur('password')"
      />
    </FormField>

    <AppButton
      type="submit"
      label="Sign in"
      loading-label="Signing in..."
      :loading="isSubmitting"
      class="w-full"
    />
  </form>
</template>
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
cd template-vue

# Install dependencies
npm install

# Run preflight security checks & launch local dev server (port 5173)
npm run dev

# Run Vue TypeScript typecheck (vue-tsc -b)
npm run typecheck

# Run unit tests (Zod validation, useForm, idempotency, real-time composables)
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
