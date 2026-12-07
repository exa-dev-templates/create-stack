---
title: Frontend Standards & Architecture
description: Feature-driven module architecture, Axios interceptors, Tailwind CSS v4, and skeleton loader guidelines
---

Both frontend templates (`template-react` and `template-vue`) are built upon a consistent, modern, modular, and high-performance enterprise architecture.

---

## 📊 Feature & Parity Matrix

| Architecture Dimension | React 19 (`template-react`) | Vue 3 (`template-vue`) |
| :--- | :--- | :--- |
| **Framework & Version** | React 19 + TypeScript (Strict) | Vue 3 (`<script setup lang="ts">`) |
| **Build Tooling** | Vite 8 + `@vitejs/plugin-react` | Vite 8 + `@vitejs/plugin-vue` |
| **CSS Engine** | Tailwind CSS v4 (`@tailwindcss/vite`) | Tailwind CSS v4 (`@tailwindcss/vite`) |
| **UI Components** | PrimeReact 10 (`lara-light-indigo` + `@layer primereact`) | PrimeVue 4 (Aura Indigo Preset + `@layer primevue`) |
| **State Management** | Zustand 5 | Pinia 3 (Setup Stores Pattern) |
| **Routing** | React Router v7 (`createBrowserRouter`) | Vue Router 5 (`createRouter`) |
| **Enterprise HTTP Client** | Axios + Bearer Cookie Auto-Injection | Axios + Bearer Cookie Auto-Injection |
| **Token Refresh Queue** | Concurrency-safe 401 buffer (`failedQueue`) | Concurrency-safe 401 buffer (`failedQueue`) |
| **Form Validation & Schema** | `Zod v4` + Custom `useForm` + Server Error Bridge | `Zod v4` + Custom `useForm` + Server Error Bridge |
| **Idempotency Protection** | Native Web Crypto UUID v4 + `useIdempotencyKey` | Native Web Crypto UUID v4 + `useIdempotencyKey` |
| **Full-Duplex WebSocket** | `useWebSocket` (Heartbeat watchdog + Reconnect Jitter) | `useWebSocket` (Heartbeat watchdog + Reconnect Jitter) |
| **Server-Sent Events (SSE)** | `useSSE` (`withCredentials: true` + Custom Events) | `useSSE` (`withCredentials: true` + Custom Events) |
| **Safe Action Buttons** | `AppButton` + `useAsyncAction` + `useForm` lock | `AppButton` + `useAsyncAction` + `useForm` lock |
| **Loading Policy** | Mandatory Skeleton Loader (Zero Spinner Policy) | Mandatory Skeleton Loader (Zero Spinner Policy) |

---

## 📂 Modular & Feature-Driven Architecture

Client code is partitioned into domain-specific modules (*feature modules*) to ensure seamless scalability as codebases grow:

```text
src/
├── api/             # Central Axios client (client.ts), interceptors, token refresh queue
├── assets/          # Static assets (images, fonts, global CSS)
├── components/      # Global & reusable UI components (ErrorBoundary, ToastProvider)
│   ├── form/        # Accessible form primitives (FormField, PasswordInput, FormAlertBanner)
│   ├── layout/      # Sidebar, Header, Breadcrumbs
│   └── ui/          # Shared UI primitives (AppButton with click & loading guard)
├── hooks/           # (React) Custom hooks (useForm, useAsyncAction, useWebSocket, useSSE, useIdempotencyKey, useDarkMode)
├── composables/     # (Vue) Composables (useForm, useAsyncAction, useWebSocket, useSSE, useIdempotencyKey, useDarkMode)
├── layouts/         # Layout shells (DashboardLayout, AuthLayout)
├── modules/         # Encapsulated feature modules per business domain
│   ├── auth/        # Login, Register, schemas (Zod v4), auth store, types, API
│   ├── dashboard/   # Dashboard widgets, metric cards
│   └── users/       # User DataTable, dialog, schemas (Zod v4), usersApi
├── pages/           # Root view-level routing (NotFound, fallback)
├── stores/          # Global state management (Zustand in React / Pinia in Vue)
├── types/           # TypeScript interfaces, types, and standard envelopes
└── utils/           # Pure helpers (validation, idempotency, cookies, formatters, logger)
```

> **Barrel Exports Pattern**: Every primary directory and feature module exports a public `index.ts`. This encourages clean, unbloated imports:
> ```ts
> import { apiClient } from '@/api';
> import { useAuthStore } from '@/modules/auth';
> import { usersApi } from '@/modules/users';
> import { getCookie, formatCurrency } from '@/utils';
> ```

---

## 🌐 Enterprise HTTP Client & Token Rotation

All REST API operations flow through the centralized Axios client (`src/api/client.ts`):
- **Bearer Token Auto-Injection**: Extracts browser access token cookies natively without external library bloat.
- **Concurrent Request Queuing on 401**: When access tokens expire, incoming requests are buffered into `failedQueue` while the refresh token executes against `/auth/refresh`. Once rotated, buffered requests are replayed transparently.
- **Global Toast Event Bridge**: Network anomalies or 4xx/5xx HTTP responses automatically broadcast an `api:toast` window event, suppressible per request via `{ skipToast: true }`.
- **Idempotency Protection & Resilient Mutation Lifecycle (`useIdempotencyKey`)**: Automatically injects standard `Idempotency-Key` and `X-Idempotency-Key` headers via `{ idempotencyKey: true | string }`. The `useIdempotencyKey` lifecycle hook/composable secures mutations against F5 browser reloads via `sessionStorage`, retains the key during timeouts and retries, and automatically cycles to a fresh key upon 2xx success.

---

## ⚡ Real-Time Streaming: WebSocket & Server-Sent Events (SSE)

Both frontend templates provide production-grade, *Native-First & Zero-Bloat* real-time utilities (zero third-party dependencies like `socket.io-client` or `event-source-polyfill` per Monorepo Rule E), designed for seamless integration with the backend distributed real-time engine (`REALTIME_BRIDGE=redis|rabbitmq|both|local`):

- **Full-Duplex WebSocket (`useWebSocket`)**:
  - Auto-reconnect with exponential backoff and random jitter to guard backend clusters against thundering herds.
  - Built-in ping/pong heartbeat watchdog keep-alive to actively detect and purge half-open sockets.
  - Automatic JSON serialization on dispatch (`send(...)`) and deserialization on reception (`onMessage`).
  - Automatic unmount lifecycle cleanup ensuring sockets close safely during route transitions.
- **Server-Sent Events (`useSSE`)**:
  - Reactive unidirectional data streaming with automated JSON payload parsing.
  - Cross-origin HTTP-only session cookie forwarding via `{ withCredentials: true }`.
  - Multi-channel event listeners via array configuration: `events: ['order_status', 'system_alert']`.
  - Fully SSR-safe execution preventing hydration mismatches in hybrid SSR environments (Next.js / Nuxt 3/4).

---

## 🛡️ Form Validation & Accessibility (`Zod v4` + `useForm`)

Both frontend templates provide schema-driven form validation powered by **Zod v4** (`src/utils/validation.ts`), unified `useForm` hooks/composables, and accessible form controls (`FormField`, `PasswordInput`, `FormAlertBanner`):

- **Schema-Driven Type Safety**: Reusable Zod v4 field builders (`rules.requiredString`, `rules.email`, `rules.strongPassword`, `rules.url`) with full static inference, cross-field `.refine()` checks, and live checklist helpers via `getPasswordChecklist()`.
- **Modern UX Timing (*Dirty + Blur then Input*)**: Defers errors until a user edits and blurs a field, and clears errors live on input as soon as corrected. Submit buttons remain clickable and focus is automatically routed to the first invalid control (`focusFirstInvalidField()`).
- **Accessible ARIA Binding**: Synchronizes `aria-invalid`, appends error IDs into `aria-describedby` via `buildAriaDescribedBy()` only while invalid, and provides non-color visual indicators alongside keyboard-accessible password unmask toggles.
- **Unified 5-Backend Error Bridge (`extractApiError`)**: Automatically extracts server field errors from `Express`, `FastAPI`, `Go Fiber`, `Spring Boot`, and `Rust Axum` validation/conflict responses directly onto form fields and `submitError`.

---

## 🎨 Design System & Styling

- **Tailwind CSS v4**: Zero-config CSS build via `@tailwindcss/vite` with `@custom-variant dark (&:where(.dark, .dark *));` so `dark:` utilities stay synchronized with the `.dark` class.
- **Prime UI Theming**:
  - `template-vue`: PrimeVue 4 with the **Aura** preset (`@primeuix/themes/aura`) customized to an **Indigo** primary palette via `definePreset`.
  - `template-react`: PrimeReact 10 using the official **`lara-light-indigo`** stylesheet (`primereact/resources/themes/lara-light-indigo/theme.css`) paired with dark mode surface tokens inside `@layer primereact`.
- **Tailwind v4 CSS Cascade Layer Order**: Explicitly declared upfront (`@layer properties, theme, base, primevue/primereact, components, utilities;`) so Tailwind Preflight (`@layer base`) never resets Prime UI component styles while Tailwind utilities (`@layer utilities`) still override defaults cleanly.
- **PrimeUI-First Policy (`frontend-ui-components.md`)**: Always use official **PrimeVue 4** / **PrimeReact 10** components (`InputText`, `IconField`, `Checkbox`, `Select`/`Dropdown`, `DatePicker`/`Calendar`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `Skeleton`, `Tabs`, `Menu`, etc.) plus `AppButton` (`@/components`) for action buttons—do not hand-roll raw HTML + Tailwind UI primitives. Reserve Tailwind CSS v4 for layout, responsive grids, spacing, typography, and visual overrides.
- **Dark Mode Support**: Initialized via `useDarkMode` with a `TopNav` theme toggle, root `<html>` `.dark` class, `prefers-color-scheme` change listener, and native `color-scheme` support.

---

## 🛡️ Mandatory Rule: Skeleton Loaders (Zero Spinner Policy)

Enforcing monorepo standards (`frontend-loading.md`):

- ❌ **STRICTLY FORBIDDEN**: Using circular spinners ("loading muter") for page transitions, profile cards, or data tables.
- ✅ **MANDATORY SKELETON**: Every asynchronous data fetch must display geometrically proportional **Skeleton Placeholders**.
- ✅ **Button Spinner Exception (`AppButton` + In-Flight Guard)**: Circular spinners are permitted **EXCLUSIVELY** within `AppButton` (`@/components`) during active user actions (Submit, Save, Delete), combined with `useForm` or `useAsyncAction` so loading buttons automatically disable and block duplicate clicks/submissions.
