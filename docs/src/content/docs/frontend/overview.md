---
title: Standar & Arsitektur Frontend
description: Panduan arsitektur feature-driven modules, Axios interceptors, Tailwind CSS v4, dan aturan skeleton loader
---

Kedua template frontend (`template-react` dan `template-vue`) dibangun di atas standar arsitektur enterprise yang konsisten, modern, modular, dan berperforma tinggi.

---

## 📊 Matriks Fitur & Paritas Template Frontend

| Dimensi Arsitektur | React 19 (`template-react`) | Vue 3 (`template-vue`) |
| :--- | :--- | :--- |
| **Framework & Versi** | React 19 + TypeScript (Strict) | Vue 3 (`<script setup lang="ts">`) |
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
| **Loading Policy** | Skeleton Loader Wajib (Dilarang Loading Muter) | Skeleton Loader Wajib (Dilarang Loading Muter) |

---

## 📂 Modular & Feature-Driven Architecture

Kode client diorganisasikan berdasarkan domain fitur (*feature modules*) untuk menjaga skalabilitas aplikasi saat basis kode berkembang besar:

```text
src/
├── api/             # Central Axios client (client.ts), interceptors, token refresh queue
├── assets/          # Static assets (gambar, font, global CSS)
├── components/      # UI components global & reusable (ErrorBoundary, ToastProvider)
│   ├── form/        # Komponen form aksesibel (FormField, PasswordInput, FormAlertBanner)
│   ├── layout/      # Sidebar, Header, Breadcrumbs
│   └── ui/          # Shared UI primitives (AppButton dengan click & loading guard)
├── hooks/           # (React) Custom hooks (useForm, useAsyncAction, useWebSocket, useSSE, useIdempotencyKey, useDarkMode)
├── composables/     # (Vue) Composables (useForm, useAsyncAction, useWebSocket, useSSE, useIdempotencyKey, useDarkMode)
├── layouts/         # Wrapper tata letak halaman (DashboardLayout, AuthLayout)
├── modules/         # Feature modules terisolasi per domain bisnis
│   ├── auth/        # Login, Register, schemas (Zod v4), auth store, types, API
│   ├── dashboard/   # Dashboard widgets, metric cards
│   └── users/       # DataTable user, dialog, schemas (Zod v4), usersApi
├── pages/           # Root view-level routing (NotFound, fallback)
├── stores/          # State management global (Zustand di React / Pinia di Vue)
├── types/           # TypeScript interfaces, types, dan standard envelopes
└── utils/           # Helper functions (validation, idempotency, cookies, formatters, logger)
```

> **Catatan Barrel Exports**: Setiap direktori utama dan modul fitur memiliki `index.ts` (Barrel Export). Ini memungkinkan impor yang ringkas dan bersih, misalnya:
> ```ts
> import { apiClient } from '@/api';
> import { useAuthStore } from '@/modules/auth';
> import { usersApi } from '@/modules/users';
> import { getCookie, formatCurrency } from '@/utils';
> ```

---

## 🌐 Enterprise HTTP Client & Token Rotation

Seluruh request API melalui Axios instance terpusat (`src/api/client.ts`):
- **Bearer Token Auto-Injection**: Membaca access token dari cookie browser secara native tanpa library luar.
- **Concurrent Request Queuing on 401**: Saat token kedaluwarsa, seluruh request paralel ditampung dalam antrean `failedQueue` sementara refresh token diputar ke `/auth/refresh`. Setelah sukses, semua request otomatis di-replay tanpa kegagalan di sisi user.
- **Global Toast Event Bridge**: Error jaringan atau HTTP 4xx/5xx otomatis memicu toast notifikasi global via window event `api:toast`, dapat dinonaktifkan per request dengan opsi `{ skipToast: true }`.
- **Proteksi Idempotency & Resiliensi Mutasi (`useIdempotencyKey`)**: Auto-inject header `Idempotency-Key` dan `X-Idempotency-Key` via opsi `{ idempotencyKey: true }` atau string. Hook/composable `useIdempotencyKey` menjamin mutasi aman dari refresh halaman (F5) via `sessionStorage`, mempertahankan key yang sama pada retry timeout/network drop, dan otomatis merotasi key saat respons sukses (2xx).

---

## ⚡ Real-Time Streaming: WebSocket & Server-Sent Events (SSE)

Kedua template frontend menyediakan utilitas real-time *Native-First & Zero-Bloat* (tanpa dependensi pihak ketiga seperti `socket.io-client` atau `event-source-polyfill` sesuai Monorepo Rule E), terintegrasi penuh dengan distributed real-time engine backend (`REALTIME_BRIDGE=redis|rabbitmq|both|local`):

- **Full-Duplex WebSocket (`useWebSocket`)**:
  - Auto-reconnect dengan strategi exponential backoff dan random jitter guna mencegah *thundering herd* pada cluster backend.
  - Heartbeat watchdog ping/pong keep-alive terintegrasi untuk mendeteksi *half-open connections*.
  - Otomatis serialize payload JSON saat mengirim pesan (`send(...)`) dan auto-deserialize saat pesan masuk (`onMessage`).
  - Lifecycle unmount cleanup otomatis untuk menutup socket saat berpindah halaman.
- **Server-Sent Events (`useSSE`)**:
  - Reaktif streaming data satu arah (*unidirectional stream*) dengan parser payload JSON otomatis.
  - Dukungan transmisi session cookie HTTP-only lintas origin via `{ withCredentials: true }`.
  - Multi-channel event listeners via opsi array `events: ['order_status', 'system_alert']`.
  - SSR-safe guard yang aman dijalankan pada runtime hybrid (Next.js / Nuxt 3/4).

---

## 🛡️ Form Validation & Aksesibilitas (`Zod v4` + `useForm`)

Kedua template frontend dilengkapi engine validasi deklaratif berbasis **Zod v4** (`src/utils/validation.ts`) yang dipadukan dengan `useForm` (React hook & Vue composable) serta komponen UI aksesibel (`FormField`, `PasswordInput`, `FormAlertBanner`):

- **Schema-Driven Type Safety**: Memakai aturan Zod v4 terstandarisasi (`rules.requiredString`, `rules.email`, `rules.strongPassword`, `rules.url`) dengan *static type inference*, dukungan validasi silang (`.refine()`), serta helper live checklist `getPasswordChecklist()`.
- **UX Timing Modern (*Dirty + Blur then Input*)**: Tidak memunculkan error sebelum pengguna mengedit field lalu keluar (`blur`). Begitu error tampil, perbaikan input langsung menghilangkan error secara real-time saat mengetik. Tombol submit tetap dapat diklik dan tidak di-disable sebelum submit.
- **Aksesibilitas WCAG & Fokus Otomatis**: Otomatis menyinkronkan `aria-invalid`, menautkan error ID ke `aria-describedby` via `buildAriaDescribedBy()` hanya saat field invalid, menyediakan indikator non-warna (ikon + teks `sr-only`), dan mengarahkan keyboard focus ke field invalid pertama (`focusFirstInvalidField()`) ketika submit gagal.
- **Unified 5-Backend Error Bridge (`extractApiError`)**: Otomatis menormalisasi payload `VALIDATION_ERROR` & `CONFLICT` dari seluruh template backend (`Express`, `FastAPI`, `Go Fiber`, `Spring Boot`, dan `Rust Axum`) langsung ke error per field maupun `submitError`.

---

## 🎨 Design System & Styling

- **Tailwind CSS v4**: Utility-first CSS engine terbaru dengan performa compile instan via `@tailwindcss/vite` serta `@custom-variant dark (&:where(.dark, .dark *));` agar varian `dark:` selalu sinkron dengan kelas `.dark`.
- **Prime UI Theme**:
  - `template-vue`: PrimeVue 4 dengan preset **Aura** (`@primeuix/themes/aura`) yang dikustomisasi ke palette primary **Indigo** via `definePreset`.
  - `template-react`: PrimeReact 10 dengan tema resmi **`lara-light-indigo`** (`primereact/resources/themes/lara-light-indigo/theme.css`) + token surface dark mode di `@layer primereact`.
- **Tailwind v4 CSS Cascade Layer Order**: Urutan layer dideklarasikan eksplisit (`@layer properties, theme, base, primevue/primereact, components, utilities;`) sehingga Tailwind Preflight (`@layer base`) tidak menimpa styling Prime UI, sementara utility Tailwind (`@layer utilities`) tetap bisa meng-override komponen Prime UI.
- **PrimeUI-First Policy (`frontend-ui-components.md`)**: Wajib memakai komponen resmi **PrimeVue 4** / **PrimeReact 10** (`InputText`, `IconField`, `Checkbox`, `Select`/`Dropdown`, `DatePicker`/`Calendar`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `Skeleton`, `Tabs`, `Menu`, dll.) serta `AppButton` (`@/components`) untuk tombol aksi — jangan membuat ulang kontrol UI dari raw HTML + Tailwind. Tailwind CSS v4 digunakan untuk layout, grid, spacing, tipografi, dan override visual.
- **Dark Mode Support**: Terintegrasi dengan `useDarkMode`, toggle tema di `TopNav`, kelas `.dark` pada `<html>`, sinkronisasi `prefers-color-scheme`, serta `color-scheme` native browser.

---

## 🛡️ Aturan Wajib: Skeleton Loader (Dilarang Loading Muter)

Sesuai aturan monorepo (`frontend-loading.md`):

- ❌ **DILARANG KERAS**: Menggunakan spinner berputar (*circular spinner / loading muter*) untuk memuat konten halaman, kartu profil, atau tabel data.
- ✅ **WAJIB SKELETON**: Setiap proses fetching data asinkron wajib menampilkan **Skeleton Placeholder** yang merefleksikan bentuk layout konten asli.
- ✅ **Pengecualian Spinner (`AppButton` + In-Flight Guard)**: Spinner berputar **HANYA** diizinkan di dalam komponen `AppButton` (`@/components`) saat aksi pengguna (Submit, Simpan, Hapus) sedang berlangsung, dipadukan dengan `useForm` atau `useAsyncAction` agar tombol otomatis `disabled` dan tidak bisa diklik ganda.
