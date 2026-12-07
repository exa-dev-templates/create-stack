---
title: React 19 Template
description: Arsitektur dashboard enterprise, Axios interceptors, auto token refresh, Zustand state management, PrimeReact Lara Indigo, dan Tailwind CSS v4
---

Template `template-react` adalah starter kit dashboard SaaS enterprise berbasis **React 19** dan **Vite**, dirancang untuk performa rendering tinggi, modularitas berbasis domain (*feature-driven modules*), manajemen autentikasi tangguh dengan Axios interceptor, serta kepatuhan penuh terhadap standar desain dan kualitas monorepo.

---

## 🚀 Tech Stack & Spesifikasi Kunci

| Komponen | Teknologi | Keterangan & Versi |
|---|---|---|
| **Framework UI** | React 19 | Concurrent features, hooks modern, compiler optimizations (`19.2+`) |
| **Build Tool & Bundler** | Vite 8 | Lightning-fast HMR, ES module native bundling (`8.1+`) |
| **Bahasa & Compiler** | TypeScript 6 | Strict type-safety, path aliases (`@/*`), `tsc -b` (`~6.0`) |
| **Styling Engine** | Tailwind CSS v4 | Zero-config CSS build via `@tailwindcss/vite` (`4.3+`) |
| **Enterprise UI Kit** | PrimeReact 10 | DataTable, Dialog, Toast, Form Inputs, Button (`10.9+`) |
| **UI Theme** | Lara Indigo (`primereact/resources/themes/lara-light-indigo`) | Tema resmi PrimeReact 10 di `@layer primereact` + dark mode tokens |
| **State Management** | Zustand 5 | Atomic, zero-boilerplate store dengan mutasi minimalis (`5.0+`) |
| **Client Routing** | React Router v7 | Nested layouts, data loaders, protected route wrappers (`7.18+`) |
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

    // Jika sedang dalam proses refresh, masukkan request ke antrean tunggu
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

Sesuai standar IETF `draft-ietf-httpapi-idempotency-key-header` dan aturan [Idempotency Protection](/standards/idempotency), template React menyediakan utilitas idempotency berbasis **Native Web Crypto API** (Zero-Bloat, tanpa package eksternal) serta hook lifecycle `useIdempotencyKey`:

- **Opsi `idempotencyKey` pada Axios**: Request interceptor membaca opsi `idempotencyKey: true` (otomatis UUID v4 baru) atau `idempotencyKey: 'custom-key'` dan menyuntikkannya ke header `Idempotency-Key` dan `X-Idempotency-Key`.
- **Convenience Methods**: Disediakan helper `api.idempotent.post()`, `api.idempotent.put()`, dan `api.idempotent.patch()`.
- **Resiliensi Browser F5 / Refresh**: Dengan parameter `scope` (contoh: `'checkout-order'`), key disimpan di `sessionStorage` dengan TTL 30 menit sehingga user yang me-refresh halaman tidak akan membuat mutasi duplikat.
- **Timeout & Retry-Safe**: Jika koneksi putus atau request timeout, key yang sama tetap dipertahankan saat tombol ditekan kembali. Key hanya otomatis diperbarui (`refreshKey()`) saat request sukses (HTTP 2xx).

```tsx title="Contoh Penggunaan useIdempotencyKey + useAsyncAction pada Form Checkout"
import React from 'react';
import api from '@/api/client';
import { AppButton } from '@/components';
import { useAsyncAction, useIdempotencyKey } from '@/hooks';

export const CheckoutForm: React.FC = () => {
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

  return (
    <div className="p-4 border rounded">
      <p className="text-xs text-gray-500 mb-2">Active Key: {key}</p>
      <AppButton
        label="Bayar Sekarang"
        loadingLabel="Memproses..."
        icon="pi pi-check"
        loading={isLoading}
        onClick={() => void handleCheckout()}
      />
    </div>
  );
};
```

---

## ⚡ State Management Global

Aplikasi menggunakan **Zustand 5** untuk state terpusat yang ringan, bebas boilerplate reducers/actions, dan memiliki performa re-render terisolasi.

### 1. Definisi Store (Zustand / Pinia)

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

### 2. Integrasi Store dalam Komponen

Komponen React dapat mengambil state atau method mutasi secara selektif untuk mencegah unnecessary re-renders:

```tsx title="src/components/layout/Header.tsx"
import React from 'react';
import { useAuthStore } from '@/modules/auth';

export const Header = () => {
  const user = useAuthStore((state) => state.user);
  const logout = useAuthStore((state) => state.logout);

  return (
    <header className="flex items-center justify-between p-4 border-b border-slate-200 dark:border-slate-800">
      <span className="text-sm font-medium">Masuk sebagai: {user?.name || 'Tamu'}</span>
      <button onClick={logout} className="text-sm text-red-500 hover:underline">
        Keluar
      </button>
    </header>
  );
};
```

---

## 🧭 Routing Deklaratif & Layout Modules

### 1. Konfigurasi Router & Nested Layouts

Menggunakan `createBrowserRouter` dari **React Router v7** dengan susunan layout bersarang (*nested layouts*):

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

### 2. Struktur Modul Fitur (Feature-Driven Modules)

Setiap domain fitur dikelompokkan secara mandiri di `src/modules/<nama-fitur>/`:

```text
src/modules/users/
├── api/
│   └── usersApi.ts       # Endpoint Axios spesifik resource user
├── components/
│   └── UserAvatar.tsx    # Komponen visual domain user
├── pages/
│   └── UsersPage.tsx     # View entrypoint /users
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

### 1. Lara Indigo Theme & Tailwind v4 CSS Layer Order

Integrasi PrimeReact 10 menggunakan stylesheet tema resmi **`lara-light-indigo`** (`primereact/resources/themes/lara-light-indigo/theme.css`) yang membungkus seluruh rule komponennya di dalam `@layer primereact`. Urutan cascade layer dideklarasikan eksplisit di baris pertama `src/index.css` agar Tailwind Preflight (`@layer base`) tidak menimpa komponen PrimeReact, sementara utility Tailwind (`@layer utilities`) tetap memiliki prioritas tertinggi:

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

Tema gelap (*Dark Mode*) diinisialisasi dari root (`App.tsx`) melalui hook `useDarkMode` dan dapat di-toggle dari `TopNav.tsx`. Kelas `.dark` pada `<html>` mengaktifkan `@custom-variant dark` Tailwind v4, variabel & surface dark mode PrimeReact di `@layer primereact`, listener `prefers-color-scheme`, serta `color-scheme` native browser.

### 3. Kebijakan PrimeReact-First

Selalu prioritaskan komponen bawaan **PrimeReact 10** (`InputText`, `IconField` + `InputIcon`, `Checkbox`, `Dropdown`, `Calendar`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `TabView`, `Menu`, `Skeleton`, `Toast`) serta wrapper `AppButton` (`@/components`) alih-alih membangun kontrol UI dari raw HTML + Tailwind. Tailwind CSS v4 difokuskan untuk layout, grid responsif, spacing, tipografi, dan override visual di atas komponen PrimeReact.

---

## 🛡️ Pola Loading: Skeleton Loader vs Action Button

Sesuai aturan arsitektur monorepo (`frontend-loading.md`), terdapat standardisasi ketat terkait status pemuatan (*loading state*):

### 1. Skeleton Loader Wajib untuk Data Asinkron

❌ **DILARANG KERAS**: Menggunakan spinner berputar (*loading muter*) untuk memuat halaman, tabel `DataTable`, daftar item, atau kartu profil.
✅ **WAJIB SKELETON**: Setiap pemuatan data asinkron wajib merender placeholder **Skeleton** berukuran proporsional:

```tsx title="Contoh Skeleton pada DataTable"
import React from 'react';
import { DataTable } from 'primereact/datatable';
import { Column } from 'primereact/column';
import { Skeleton } from 'primereact/skeleton';

export const UserTableSkeleton = () => {
  const dummyRows = Array.from({ length: 5 }, (_, i) => ({ id: String(i) }));

  return (
    <DataTable value={dummyRows} className="p-datatable-sm">
      <Column header="Nama" body={() => <Skeleton width="70%" height="1.25rem" />} />
      <Column header="Email" body={() => <Skeleton width="90%" height="1.25rem" />} />
      <Column header="Peran" body={() => <Skeleton width="40%" height="1.25rem" />} />
      <Column header="Aksi" body={() => <Skeleton shape="circle" size="2rem" />} />
    </DataTable>
  );
};
```

### 2. Button Spinner Interaktif (`AppButton` + `useAsyncAction`)

✅ Spinner berputar **HANYA** diizinkan di dalam komponen `AppButton` (`@/components`) saat aksi pengguna sedang diproses (Submit form, Hapus item, Simpan perubahan). `AppButton` otomatis menggabungkan `disabled = Boolean(disabled || loading)`, menyetel `aria-busy`, dan memblokir `onClick` selama loading. Untuk tombol non-form, padukan dengan `useAsyncAction` untuk in-flight ref lock sinkron:

```tsx title="Contoh AppButton + useAsyncAction"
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

## ⚡ Real-Time Streaming: Hooks `useWebSocket` & `useSSE`

Template React menyediakan custom hooks real-time native di `src/hooks/` yang teroptimasi penuh untuk **React 19** (kompatibel dengan React Compiler) dan **Next.js** (SSR-safe), bebas dari dependensi pihak ketiga (*Zero-Bloat* sesuai Monorepo Rule E):

- **`useWebSocket<TIn, TOut>`**: Full-duplex WebSocket hook dengan auto-reconnect (exponential backoff + jitter), heartbeat ping/pong watchdog, auto JSON parsing, dan unmount cleanup.
- **`useSSE<T>`**: Server-Sent Events hook reaktif dengan dukungan HTTP-only session cookie (`withCredentials: true`), custom event channels, dan tipe generik yang aman.

### 1. Contoh Penggunaan `useWebSocket`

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

### 2. Contoh Penggunaan `useSSE`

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

Template React menggunakan `zod` v4 bersama custom hook `useForm` (`@/hooks/useForm`), utilitas validasi (`@/utils/validation`), serta komponen UI aksesibel (`FormField`, `PasswordInput`, `FormAlertBanner` di `@/components`). Pola ini sudah diimplementasikan penuh di `LoginPage`, `RegisterPage` (`/auth/register`), dan `CreateUserDialog` (`UsersPage`).

```mermaid
flowchart TD
    Edit["User mengetik di Input"] --> SetVal["form.setValue()\n(Tandai dirty + bersihkan submitError)"]
    SetVal --> Blur{"User keluar field (blur)?"}
    Blur -->|Ya, dirty| ValField["Validasi field via Zod v4\n& tandai touched"]
    ValField -->|Invalid| ShowErr["Tampilkan pesan error + aria-invalid\n(Hapus otomatis saat dikoreksi)"]
    Edit --> Submit["User menekan Submit (noValidate)"]
    Submit --> ValAll{"Validasi seluruh schema"}
    ValAll -->|Gagal| FocusFirst["Tampilkan semua error\n& focusFirstInvalidField()"]
    ValAll -->|Lolos| RunSubmit["Jalankan onSubmit(validatedData)\n(isSubmitting = true)"]
    RunSubmit -->|API 4xx / 422 / 409| Bridge["extractApiError()\n(Normalisasi Express/FastAPI/Go/Java/Rust)"]
    Bridge --> MapErr["Petakan fieldErrors + set submitError\n(FormAlertBanner)"]
```

### 1. Skema `Zod v4` & Reusable Field Rules (`src/utils/validation.ts`)

Alih-alih menulis regex berulang di setiap halaman, template menyediakan objek builder `rules` yang memakai validator non-deprecated top-level Zod v4 (`z.email()`, `z.url()`) serta helper checklist kekuatan password:

- **`rules.requiredString(label, { min, max })`**: String wajib isi dengan `.trim()` otomatis.
- **`rules.email(label)`**: Validasi format email non-kosong.
- **`rules.strongPassword(label, { min, max })`**: Enforce panjang 8–72 karakter, minimal 1 huruf besar, huruf kecil, angka, dan karakter spesial (`[!@#$%^&*(),.?":{}|<>]`).
- **`rules.url(label)`**: Validasi format URL lengkap.
- **`getPasswordChecklist(password)`**: Mengembalikan status 5 kriteria kekuatan password secara reaktif untuk helper UI pada form registrasi (`RegisterPage`).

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

### 2. Hook `useForm`: State, Actions & UX Timing

Hook `useForm` (`src/hooks/useForm.ts`) mengorkestrasi seluruh state form dan validasi berbasis skema tanpa bergantung pada form library eksternal (*Zero-Bloat* sesuai Monorepo Rule E):

| Properti / Method | Tipe / Kegunaan |
|---|---|
| `values` / `errors` / `touched` | Nilai form saat ini, map pesan error per field, serta status field yang sudah disentuh |
| `isDirty` / `isSubmitting` / `submitCount` | Status perubahan form, indikator loading saat `onSubmit` aktif, dan jumlah percobaan submit |
| `submitError` / `setSubmitError` | Pesan error global tingkat form (misalnya `INVALID_CREDENTIALS` dari API) |
| `setValue(field, value)` | Mengubah nilai field, menandai `dirty`, menghapus `submitError`, dan memvalidasi ulang jika error sedang aktif |
| `handleBlur(field)` | Memicu validasi **hanya jika field sudah `dirty` atau pernah di-submit** (*Dirty + Blur then Input* UX) |
| `setFieldError` / `setErrors` / `validateForm` | Kontrol manual error atau validasi eksplisit seluruh form (`focusFirstInvalidField`) |
| `handleSubmit(event)` | Memiliki in-flight ref lock (`isSubmittingRef`), validasi penuh -> fokus input invalid pertama jika gagal, atau jalankan `onSubmit` |
| `reset(nextValues?)` | Mengembalikan form, status `dirty`, `touched`, dan `errors` ke kondisi awal (berguna saat menutup `Dialog`) |

> **Strategi UX Modern (*Dirty + Blur then Input*)**: Pengguna tidak langsung diserbu pesan error hanya karena klik masuk dan keluar dari input kosong sebelum mengisinya. Namun, setelah user mengetik dan keluar (`blur`), atau setelah menekan tombol Submit, error akan tampil dan otomatis hilang seketika saat input diperbaiki.

### 3. Komponen Form Aksesibel (`@/components/form`) & ARIA Helpers

Template menyediakan 3 komponen form standar **WCAG 2.1 AA** di `src/components/form/`:

- **`FormField`**: Merender `<label htmlFor={id}>`, indikator `*` (`aria-hidden="true"`), teks bantuan opsional (`#${id}-hint`), serta pesan error (`#${id}-error`) lengkap dengan ikon `pi pi-exclamation-circle` dan teks `<span className="sr-only">Error: </span>` untuk screen reader.
- **`PasswordInput`**: Membungkus PrimeReact `InputText` dengan tombol Show/Hide password berbasis keyboard (`aria-pressed`, `aria-label="Show password"` / `"Hide password"`, `type="button"`), `autoComplete`, dan `enterKeyHint`.
- **`FormAlertBanner`**: Banner peringatan (`role="alert"`, `aria-live="polite"`) untuk menampilkan `form.submitError` tingkat form.
- **`buildAriaDescribedBy(fieldId, { hasHint, hasError })`**: Helper dari `@/utils` yang menautkan ID `${id}-error` ke `aria-describedby` **hanya** saat field sedang invalid.

### 4. Normalisasi Error 5 Backend (`extractApiError`)

Ketika `onSubmit` melempar `AxiosError` (HTTP 400, 422 `VALIDATION_ERROR`, atau 409 `CONFLICT`), `useForm` otomatis memanggil `extractApiError(error)` untuk menormalkan format payload yang berbeda-beda dari seluruh 5 template backend monorepo:

| Backend Template | Format Payload Error Backend | Perilaku Pemetaan Otomatis Frontend |
|---|---|---|
| **Express (`Zod`)** | `data.errors` array atau konflik `{ field }` | Dipetakan ke `form.errors[field]` |
| **FastAPI (`Pydantic`)** | List issue validasi di `data` | Dipetakan ke `form.errors[field]` |
| **Go (`validator/v10`)** | List struct PascalCase (`Email`, `Password`) | Dikonversi ke camelCase (`email`, `password`) ke `form.errors` |
| **Java (`Spring Boot`)** | Map key-value `{ field: message }` di `data` | Dipetakan langsung ke `form.errors[field]` |
| **Rust (`Axum`)** | Array issue atau objek `errors` | Dipetakan ke `form.errors[field]` |

Jika respons berisi error non-field (contoh: `401 Unauthorized` / `INVALID_CREDENTIALS`), pesan otomatis masuk ke `form.submitError` dan muncul di `FormAlertBanner`.

### 5. Contoh Implementasi Lengkap (`LoginPage.tsx`)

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

## ⚙️ Variabel Lingkungan & Konfigurasi

```ini title=".env"
# URL Gateway Backend REST API
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ Perintah Pengembangan & Quality Gates

```bash title="Terminal"
cd template-react

# Install dependensi
npm install

# Menjalankan preflight audit & start local dev server (port 5173)
npm run dev

# Verifikasi type check TypeScript (tsc -b)
npm run typecheck

# Menjalankan unit test (validasi Zod, useForm, idempotency, real-time hooks)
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
