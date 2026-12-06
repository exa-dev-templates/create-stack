---
description: Mandatory skeleton loaders for frontend data fetching and content loading, strictly prohibiting circular spinners except on action buttons
trigger: glob
globs: "**/*.{tsx,vue,jsx,ts,js}"
---

# Frontend Loading & Skeleton Rules

Semua kode frontend (React dan Vue) **WAJIB** mematuhi aturan penanganan status pemuatan (*loading state*) berikut:

---

## 1. WAJIB Menggunakan Skeleton untuk Data Fetching & List/Table Content

- Setiap kali komponen menunggu respon API (fetch data), render awal halaman (*initial load*), atau menampilkan list/table:
  - **WAJIB** merender komponen **Skeleton Loader** (baik dari PrimeReact/PrimeVue `Skeleton` maupun Tailwind `animate-pulse`).
  - Skeleton harus memiliki bentuk, proporsi, dan dimensi yang mirip dengan konten akhir yang akan dimuat (garis skeleton untuk teks, baris tabel skeleton untuk `DataTable`, avatar skeleton bulat untuk profil).
  - Tujuannya adalah mengeliminasi *Cumulative Layout Shift* (CLS) dan memberikan visual feedback yang informatif kepada pengguna.

---

## 2. DILARANG KERAS: Loading Muter (Circular Spinner) untuk Konten

- ❌ **DILARANG KERAS** menggunakan circular spinner / "loading muter" (seperti `ProgressSpinner`, `Spinner`, icon `pi pi-spin pi-spinner`, class CSS `animate-spin`, atau full-page loading spinner overlay) untuk:
  - Initial load halaman / route-level page loading.
  - Pemuatan data tabel (`DataTable`) atau list item.
  - Pemuatan kartu/grid card atau statistik dashboard.
  - Pemuatan detail profil atau formulir.
- ❌ **DILARANG** membiarkan halaman kosong putih saat menunggu data API.

---

## 3. Pengecualian Resmi: HANYA untuk Tombol Interaktif ("Kecuali Button")

- ✅ Loading berputar (spinner) **HANYA DIPERBOLEHKAN** di dalam komponen **Button** saat tombol aksi tersebut sedang memproses request/mutasi:
  - Tombol Submit form, Login, Simpan Data, Update, atau Hapus.
- **WAJIB Gunakan `AppButton` (`@/components`)**:
  - **WAJIB** menggunakan wrapper `AppButton` dari `@/components` (alih-alih `primevue/button` / `primereact/button` secara langsung) untuk tombol aksi dan tombol dengan state `loading`:
    - Vue: `<AppButton label="Simpan" loading-label="Menyimpan..." :loading="isSubmitting" @click="handleSave" />`
    - React: `<AppButton label="Simpan" loadingLabel="Menyimpan..." loading={isSubmitting} onClick={handleSave} />`
  - `AppButton` secara otomatis menggabungkan `disabled = Boolean(disabled || loading)`, menyetel `aria-busy` & `aria-disabled`, serta memblokir event `@click`/`onClick` di JavaScript selama `loading` aktif.
  - **Kenapa tidak pakai raw `<Button>` PrimeVue langsung?** Di PrimeVue 4, `mergeProps` menggabungkan `$attrs` terakhir sehingga passing `:disabled="otherCondition"` (saat `false`) menimpa `disabled` internal milik `:loading="true"` dan membuat tombol tetap bisa diklik saat spinner berputar; selain itu PrimeVue `Button` tidak memblokir `@click` pada target non-`<button>` (`as="a"` / `asChild`).
- **WAJIB In-Flight Guard di Handler**:
  - Jika terpaksa memakai raw `<Button>`, wajib kombinasikan `:disabled="isSubmitting || otherCondition"` (jangan pernah `:disabled="otherCondition"` saja saat `:loading` dipakai).
  - Setiap handler asinkron **WAJIB** memiliki lock sinkron agar double-click cepat atau tekan `Enter` berulang di form tidak memicu request ganda: gunakan `useForm` (sudah memiliki in-flight guard) untuk form, atau `useAsyncAction` (`@/composables` di Vue / `@/hooks` di React) / guard `if (isLoading) return` untuk tombol aksi non-form.
