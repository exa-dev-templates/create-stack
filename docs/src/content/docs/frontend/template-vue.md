---
title: Vue 3 Template
description: Arsitektur dashboard enterprise, SFC <script setup lang="ts">, Axios interceptors, Pinia setup stores, PrimeVue Aura, dan Tailwind CSS v4
---

Template `template-vue` adalah starter kit dashboard SaaS enterprise berbasis **Vue 3** dan **Vite**, dirancang untuk performa tinggi dengan Single File Components (`<script setup lang="ts">`), modularitas domain (*feature-driven modules*), manajemen autentikasi tangguh dengan Axios interceptor, serta integrasi mulus dengan PrimeVue Aura dan Tailwind CSS v4.

---

## 🚀 Tech Stack & Spesifikasi Kunci

| Komponen | Teknologi | Keterangan & Versi |
|---|---|---|
| **Framework UI** | Vue 3 | Reactivity engine, `<script setup lang="ts">`, SFC compiler (`3.5+`) |
| **Build Tool & Bundler** | Vite 8 | Lightning-fast HMR, `vite-plugin-vue-devtools` (`8.1+`) |
| **Bahasa & Compiler** | TypeScript 6 | Strict type-safety, path aliases (`@/*`), `vue-tsc -b` (`~6.0`) |
| **Styling Engine** | Tailwind CSS v4 | Zero-config CSS build via `@tailwindcss/vite` (`4.3+`) |
| **Enterprise UI Kit** | PrimeVue 4 | DataTable, Dialog, Toast, Form Inputs, Button (`4.5+`) |
| **UI Theme Preset** | Aura (`@primeuix/themes`) | Desain minimalis enterprise modern dengan CSS cascade layers |
| **State Management** | Pinia 3 | Setup stores composable (`defineStore`), zero mutation boilerplate (`3.0+`) |
| **Client Routing** | Vue Router 5 | Nested layouts, dynamic imports, navigation guards (`5.1+`) |
| **HTTP Client** | Axios 1.21+ | Auto-refresh token 401, concurrent request queue, global toast |
| **Form & Validasi** | Zod 4 + `useForm` | Schema-driven validation (`4.6+`), dirty/blur UX, 5-backend error bridge |
| **Port Development** | `5173` | Default URL: [http://localhost:5173](http://localhost:5173) |

---

## 🌐 Enterprise HTTP Client (Axios & Token Refresh)

Komunikasi REST API dipusatkan di `src/api/client.ts`. Axios instance ini dikonfigurasi untuk menangani siklus hidup autentikasi token JWT secara transparan, termasuk antrean request saat refresh token sedang berlangsung.

```mermaid
flowchart TD
    Req["Request Client"] --> ReqInt["Request Interceptor\n(Inject Bearer Token from Cookie)"]
    ReqInt --> Backend["Backend API Gateway"]
    
    Backend -->|2xx Success| Res200["Response Interceptor\n(Deliver JSON Data)"]
    Backend -->|401 Unauthorized| Detect401{"Apakah Token Expired?"}
    
    Detect401 -->|Ya, Belum Refresh| CallRefresh["POST /auth/refresh\n(via isolated refreshClient)"]
    Detect401 -->|Sedang Refreshing| QueueReq["Masuk failedQueue[]\n(Menunggu Token Baru)"]
    
    CallRefresh -->|Refresh Sukses| UpdateCookie["Update Cookie 'access_token'\n& Flush failedQueue[]"]
    UpdateCookie --> RetryReq["Otomatis Retry Request Semula"]
    
    CallRefresh -->|Refresh Gagal| ExpireSession["Hapus Cookie, Trigger 'auth:session-expired'\n& Tampilkan Toast Session Expired"]
```

### 1. Inisialisasi Client & Konfigurasi Basis

Menggunakan konfigurasi `withCredentials: true` untuk pertukaran cookie aman (*HTTP-only refresh token*):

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

// Dedicated unintercepted client untuk endpoint refresh mencegah infinite loop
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

### 2. Request Interceptor: Injeksi Bearer Token

Setiap request otomatis menyematkan token akses dari cookie browser jika header `Authorization` belum terpasang:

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

Ketika backend mengembalikan HTTP `401 Unauthorized`, response interceptor mengunci siklus refresh, menampung request paralel lainnya ke dalam antrean `failedQueue`, mengeksekusi rotasi token ke `/auth/refresh`, lalu melakukan *replay* otomatis pada request yang tertunda:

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

### 4. Global Toast Bridge & Penanganan Error

Untuk mencegah kode boilerplate toast berulang di setiap pemanggilan API, Axios interceptor secara otomatis menyiarkan event global `api:toast` pada kegagalan jaringan atau HTTP 4xx/5xx:

- **Deteksi HTTP 429 (Rate Limit Exceeded)**: Jika client melebihi kuota request, interceptor membaca header `Retry-After` dari respons backend dan secara otomatis menampilkan toast peringatan: `"Too many requests. Please try again after <detik> seconds."` dengan title `RATE_LIMIT_EXCEEDED`.
- **Network / Offline Fallback**: Menampilkan toast `Network Error` saat perangkat terputus dari koneksi internet atau gateway tidak terjangkau.
- **Opsi `skipToast`**: Jika sebuah pemanggilan API ingin menangani error secara kustom tanpa memunculkan toast otomatis, cukup sertakan opsi `{ skipToast: true }` pada konfigurasi request:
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

### 5. Utilitas Idempotency & Resiliensi Mutasi (useIdempotencyKey)

Sesuai standar IETF `draft-ietf-httpapi-idempotency-key-header` dan aturan [Idempotency Protection](/standards/idempotency), template Vue menyediakan utilitas idempotency berbasis **Native Web Crypto API** (Zero-Bloat, tanpa package eksternal) serta composable lifecycle `useIdempotencyKey`:

- **Opsi `idempotencyKey` pada Axios**: Request interceptor membaca opsi `idempotencyKey: true` (otomatis UUID v4 baru) atau `idempotencyKey: 'custom-key'` dan menyuntikkannya ke header `Idempotency-Key` dan `X-Idempotency-Key`.
- **Convenience Methods**: Disediakan helper `api.idempotent.post()`, `api.idempotent.put()`, dan `api.idempotent.patch()`.
- **Resiliensi Browser F5 / Refresh**: Dengan parameter `scope` (contoh: `'checkout-order'`), key disimpan di `sessionStorage` dengan TTL 30 menit sehingga user yang me-refresh halaman tidak akan membuat mutasi duplikat.
- **Timeout & Retry-Safe**: Jika koneksi putus atau request timeout, key yang sama tetap dipertahankan saat tombol ditekan kembali. Key hanya otomatis diperbarui (`refreshKey()`) saat request sukses (HTTP 2xx).

```vue title="Contoh Penggunaan useIdempotencyKey + useAsyncAction pada Form Checkout"
<script setup lang="ts">
import api from '@/api/client';
import { AppButton } from '@/components';
import { useAsyncAction, useIdempotencyKey } from '@/composables';

const { key, execute } = useIdempotencyKey({ scope: 'checkout-order' });
const { isLoading, execute: handleCheckout } = useAsyncAction(async () => {
  // execute() mempertahankan key jika error/timeout, dan otomatis merotasi key saat 2xx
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
      label="Bayar Sekarang"
      loading-label="Memproses..."
      icon="pi pi-check"
      :loading="isLoading"
      @click="handleCheckout"
    />
  </div>
</template>
```

---

## ⚡ State Management Global

Aplikasi menggunakan **Pinia 3** dengan pola **Setup Stores** (`defineStore` berbasis Composition API), memberikan *type-inference* sempurna dan kode modular yang bersih.

### 1. Definisi Store (Zustand / Pinia)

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

### 2. Integrasi Store dalam Komponen

Komponen Vue mengonsumsi store langsung dalam `<script setup lang="ts">` dengan reaktivitas native:

```vue title="src/components/layout/Header.vue"
<script setup lang="ts">
import { useAuthStore } from '@/modules/auth';

const authStore = useAuthStore();
</script>

<template>
  <header class="flex items-center justify-between p-4 border-b border-slate-200 dark:border-slate-800">
    <span class="text-sm font-medium">Masuk sebagai: {{ authStore.user?.name || 'Tamu' }}</span>
    <button @click="authStore.logout" class="text-sm text-red-500 hover:underline">
      Keluar
    </button>
  </header>
</template>
```

---

## 🧭 Routing Deklaratif & Layout Modules

### 1. Konfigurasi Router & Nested Layouts

Menggunakan `createRouter` dari **Vue Router 5** dengan pemisahan tata letak halaman (*nested layouts*) dan *lazy-loading*:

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

### 2. Struktur Modul Fitur (Feature-Driven Modules)

Setiap domain fitur dikelompokkan secara mandiri di `src/modules/<nama-fitur>/`:

```text
src/modules/users/
├── api/
│   └── usersApi.ts       # Endpoint Axios spesifik resource user
├── components/
│   └── UserAvatar.vue    # Komponen visual domain user
├── pages/
│   └── UsersPage.vue     # View entrypoint /users
├── types/
│   └── index.ts          # Interface User, UserFilter, dll.
└── index.ts              # Barrel export publik untuk modul
```

Contoh pemanggilan API per modul dengan Axios wrapper:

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

Integrasi PrimeVue 4 menggunakan preset **Aura** dari `@primeuix/themes` yang dikustomisasi ke palette primary **Indigo** via `definePreset`. Urutan cascade layer CSS diselaraskan dengan Tailwind CSS v4 (`properties, theme, base, primevue, components, utilities`) di `src/main.ts` maupun `src/style.css` agar Tailwind Preflight (`@layer base`) tidak menimpa komponen PrimeVue, sementara utility class Tailwind (`@layer utilities`) tetap memiliki prioritas tertinggi:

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

Tema gelap (*Dark Mode*) diinisialisasi sejak root (`App.vue`) via composable `useDarkMode` dan dilengkapi tombol toggle di `TopNav.vue`. Kelas `.dark` pada `<html>` bekerja serempak dengan `@custom-variant dark` Tailwind v4, `darkModeSelector: '.dark'` PrimeVue, listener perubahan `prefers-color-scheme`, serta `color-scheme` native browser.

### 3. Kebijakan PrimeVue-First

Selalu prioritaskan komponen bawaan **PrimeVue 4** (`InputText`, `IconField` + `InputIcon`, `Checkbox`, `Select`, `DatePicker`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `Tabs`, `Menu`, `Skeleton`, `Toast`) serta wrapper `AppButton` (`@/components`) alih-alih membangun kontrol UI dari raw HTML + Tailwind. Tailwind CSS v4 difokuskan untuk layout, grid responsif, spacing, tipografi, dan override visual di atas komponen PrimeVue.

---

## 🛡️ Pola Loading: Skeleton Loader vs Action Button

Sesuai aturan arsitektur monorepo (`frontend-loading.md`), terdapat standardisasi ketat terkait status pemuatan (*loading state*):

### 1. Skeleton Loader Wajib untuk Data Asinkron

❌ **DILARANG KERAS**: Menggunakan spinner berputar (*loading muter*) untuk memuat halaman, tabel `DataTable`, daftar item, atau kartu profil.
✅ **WAJIB SKELETON**: Setiap pemuatan data asinkron wajib merender placeholder **Skeleton** berukuran proporsional:

```vue title="Contoh Skeleton pada DataTable"
<script setup lang="ts">
import Column from 'primevue/column';
import DataTable from 'primevue/datatable';
import Skeleton from 'primevue/skeleton';

const dummyRows = Array.from({ length: 5 }, (_, i) => ({ id: String(i) }));
</script>

<template>
  <DataTable :value="dummyRows" class="p-datatable-sm">
    <Column header="Nama">
      <template #body><Skeleton width="70%" height="1.25rem" /></template>
    </Column>
    <Column header="Email">
      <template #body><Skeleton width="90%" height="1.25rem" /></template>
    </Column>
    <Column header="Peran">
      <template #body><Skeleton width="40%" height="1.25rem" /></template>
    </Column>
    <Column header="Aksi">
      <template #body><Skeleton shape="circle" size="2rem" /></template>
    </Column>
  </DataTable>
</template>
```

### 2. Button Spinner Interaktif (`AppButton` + `useAsyncAction`)

✅ Spinner berputar **HANYA** diizinkan di dalam komponen `AppButton` (`@/components`) saat aksi pengguna sedang diproses (Submit form, Hapus item, Simpan perubahan). `AppButton` otomatis menggabungkan `disabled = Boolean(disabled || loading)`, menyetel `aria-busy`, dan memblokir `@click` saat loading aktif (mencegah bug `mergeProps` PrimeVue 4). Untuk aksi non-form, padukan dengan `useAsyncAction` untuk in-flight lock sinkron:

```vue title="Contoh AppButton + useAsyncAction"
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

## ⚡ Real-Time Streaming: Composables `useWebSocket` & `useSSE`

Template Vue menyediakan composables real-time native siap pakai di `src/composables/` tanpa dependensi eksternal (100% *Zero-Bloat* dan *Native-First* sesuai Monorepo Rule E), kompatibel penuh dengan **Vue 3** dan **Nuxt 3/4**:

- **`useWebSocket<TIn, TOut>`**: Full-duplex WebSocket client dengan auto-reconnect (exponential backoff + jitter), heartbeat keep-alive ping/pong, auto JSON parser, dan lifecycle cleanup otomatis.
- **`useSSE<T>`**: Server-Sent Events (SSE) client reaktif dengan HTTP-only cookie support (`withCredentials: true`), dynamic event listeners, SSR-safe guard, dan type-safe payload.

### 1. Contoh Penggunaan `useWebSocket`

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

### 2. Contoh Penggunaan `useSSE`

```vue title="src/modules/notifications/components/LiveNotificationFeed.vue"
<script setup lang="ts">
import { useSSE } from '@/composables';

interface NotificationPayload {
  id: string;
  title: string;
  timestamp: string;
}

const { status, isConnected, data } = useSSE<NotificationPayload>('http://localhost:3000/api/v1/notifications/stream', {
  withCredentials: true, // Otomatis menyertakan HTTP-only session cookie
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

Template Vue menggunakan `zod` v4 bersama composable reaktif `useForm` (`@/composables/useForm`), utilitas validasi (`@/utils/validation`), serta komponen UI aksesibel (`FormField`, `PasswordInput`, `FormAlertBanner` di `@/components`). Pola ini sudah diterapkan penuh di `LoginPage`, `RegisterPage` (`/auth/register`), dan `CreateUserDialog` (`UsersPage`).

```mermaid
flowchart TD
    Edit["User mengetik (v-model)"] --> HandleIn["handleInput()\n(Tandai dirty + bersihkan submitError)"]
    HandleIn --> Blur{"User keluar field (blur)?"}
    Blur -->|Ya, dirty| ValField["Validasi field via Zod v4\n& tandai touched"]
    ValField -->|Invalid| ShowErr["Tampilkan error + aria-invalid\n(Hapus otomatis saat dikoreksi)"]
    Edit --> Submit["User menekan Submit (novalidate)"]
    Submit --> ValAll{"Validasi seluruh schema"}
    ValAll -->|Gagal| FocusFirst["Tampilkan semua error\n& focusFirstInvalidField()"]
    ValAll -->|Lolos| RunSubmit["Jalankan onSubmit(validatedData)\n(isSubmitting = true)"]
    RunSubmit -->|API 4xx / 422 / 409| Bridge["extractApiError()\n(Normalisasi Express/FastAPI/Go/Java/Rust)"]
    Bridge --> MapErr["Petakan errors reactive + submitError\n(FormAlertBanner)"]
```

### 1. Skema `Zod v4` & Reusable Field Rules (`src/utils/validation.ts`)

Seluruh aturan form terpusat pada objek builder `rules` dengan validator non-deprecated top-level Zod v4 (`z.email()`, `z.url()`) serta helper checklist kekuatan password:

- **`rules.requiredString(label, { min, max })`**: String wajib isi dengan `.trim()` otomatis.
- **`rules.email(label)`**: Validasi format email non-kosong.
- **`rules.strongPassword(label, { min, max })`**: Enforce panjang 8–72 karakter, minimal 1 huruf besar, huruf kecil, angka, dan karakter spesial (`[!@#$%^&*(),.?":{}|<>]`).
- **`rules.url(label)`**: Validasi format URL lengkap.
- **`getPasswordChecklist(password)`**: Menghitung 5 status kriteria password secara reaktif untuk checklist UI (`RegisterPage`).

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

### 2. Composable `useForm`: Reaktivitas & UX Timing

Composable `useForm` (`src/composables/useForm.ts`) memanfaatkan `reactive()` dan `ref()` bawaan Vue 3 tanpa dependensi library form tambahan (*Zero-Bloat* sesuai Monorepo Rule E):

| Properti / Method | Tipe & Kegunaan |
|---|---|
| `values` / `errors` / `touched` | Reactive object `values`, `errors`, dan `ComputedRef` `touched` |
| `isDirty` / `isSubmitting` / `submitCount` | `ComputedRef<boolean>` `isDirty`, `Ref<boolean>` `isSubmitting`, dan `submitCount` |
| `submitError` / `setSubmitError` | `Ref<string \| null>` untuk error tingkat form (contoh: `INVALID_CREDENTIALS`) |
| `handleInput(field)` / `setValue(field, val)` | Menandai field `dirty`, menghapus `submitError`, dan memvalidasi live saat error aktif |
| `handleBlur(field)` | Memicu validasi **hanya jika field sudah `dirty` atau pernah di-submit** (*Dirty + Blur then Input* UX) |
| `setFieldError` / `setErrors` / `validateForm` | Penetapan error manual atau validasi eksplisit seluruh form (`focusFirstInvalidField`) |
| `handleSubmit(event)` | Memiliki in-flight lock (`isSubmitting`), validasi penuh -> fokus input invalid pertama jika gagal, atau jalankan `onSubmit` |
| `reset(nextValues?)` | Mereset seluruh `values`, `dirty`, `touched`, dan `errors` (berguna saat modal `Dialog` ditutup) |

> **Strategi UX Modern (*Dirty + Blur then Input*)**: Pengguna tidak langsung diserbu pesan error hanya karena klik masuk dan keluar dari input kosong sebelum mengisinya. Namun, setelah user mengetik dan keluar (`blur`), atau setelah menekan Submit, error tampil dan langsung hilang begitu input diperbaiki.

### 3. Komponen Form Aksesibel (`@/components/form`) & ARIA Helpers

Template menyediakan 3 komponen form standar **WCAG 2.1 AA** di `src/components/form/`:

- **`FormField`**: Merender `<label :for="id">`, tanda `*` (`aria-hidden="true"`), hint (`#${id}-hint`), serta pesan error (`#${id}-error`) dengan ikon `pi pi-exclamation-circle` dan teks `<span class="sr-only">Error: </span>`.
- **`PasswordInput`**: Membungkus PrimeVue `InputText` dengan toggle Show/Hide password berbasis keyboard (`aria-pressed`, `aria-label="Show password"` / `"Hide password"`, `type="button"`), `autocomplete`, dan `enterkeyhint`.
- **`FormAlertBanner`**: Banner peringatan (`role="alert"`, `aria-live="polite"`) untuk `submitError` tingkat form.
- **`buildAriaDescribedBy(fieldId, { hasHint, hasError })`**: Helper dari `@/utils` yang menautkan ID `${id}-error` ke `aria-describedby` **hanya** saat field sedang invalid.

### 4. Normalisasi Error 5 Backend (`extractApiError`)

Ketika `onSubmit` gagal akibat `AxiosError` (HTTP 400, 422 `VALIDATION_ERROR`, atau 409 `CONFLICT`), `useForm` memanggil `extractApiError(error)` untuk menyeragamkan format error dari seluruh 5 template backend monorepo:

| Backend Template | Format Payload Error Backend | Perilaku Pemetaan Otomatis Frontend |
|---|---|---|
| **Express (`Zod`)** | `data.errors` array atau konflik `{ field }` | Dipetakan ke `errors[field]` |
| **FastAPI (`Pydantic`)** | List issue validasi di `data` | Dipetakan ke `errors[field]` |
| **Go (`validator/v10`)** | List struct PascalCase (`Email`, `Password`) | Dikonversi ke camelCase (`email`, `password`) ke `errors` |
| **Java (`Spring Boot`)** | Map key-value `{ field: message }` di `data` | Dipetakan langsung ke `errors[field]` |
| **Rust (`Axum`)** | Array issue atau objek `errors` | Dipetakan ke `errors[field]` |

Error non-field (contoh: `401 Unauthorized` / `INVALID_CREDENTIALS`) otomatis mengisi `submitError.value` untuk dirender oleh `FormAlertBanner`.

### 5. Contoh Implementasi Lengkap (`LoginPage.vue`)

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

## ⚙️ Variabel Lingkungan & Konfigurasi

```ini title=".env"
# URL Gateway Backend REST API
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ Perintah Pengembangan & Quality Gates

```bash title="Terminal"
cd template-vue

# Install dependensi
npm install

# Menjalankan preflight audit & start local dev server (port 5173)
npm run dev

# Verifikasi type check TypeScript (vue-tsc -b)
npm run typecheck

# Menjalankan unit test (validasi Zod, useForm, idempotency, real-time composables)
npm test

# Menjalankan static linter ESLint dengan auto-fix
npm run lint

# Format berkas source code via Prettier
npm run format

# Menjalankan verifikasi keamanan mandiri (npm audit + typecheck)
npm run preflight

# Build bundle produksi teroptimasi
npm run build

# Preview build produksi secara lokal
npm run preview
```
