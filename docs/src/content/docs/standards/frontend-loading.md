---
title: Frontend Loading State & Skeleton Loaders
description: Aturan wajib penggunaan skeleton loader dan larangan spinner berputar pada halaman
---

Aturan ini berlaku wajib di seluruh template frontend (`template-react` dan `template-vue`).

---

## 🚫 Larangan Keras: Circular Loading Spinner ("Loading Muter")

❌ **DILARANG KERAS** menggunakan spinner berputar (circular progress indicator) untuk:
- Memuat halaman penuh (*full-page initial load*)
- Memuat tabel data (*DataTable*)
- Memuat daftar kartu (*Card list / grid*)
- Memuat formulir detail profil atau pengaturan

**Alasan UX**: Circular spinner menyebabkan *Cumulative Layout Shift* (CLS) tinggi dan membuat aplikasi terasa lambat serta tidak profesional.

---

## ✅ Wajib: Skeleton Loader Placeholder

Setiap pemuatan data asinkron wajib menampilkan **Skeleton Placeholder** yang merepresentasikan bentuk akhir dari konten yang sedang diambil:
- Untuk tabel: Tampilkan deretan garis baris skeleton.
- Untuk kartu profil: Tampilkan lingkaran skeleton untuk avatar dan garis skeleton untuk nama/jabatan.
- Untuk grafik: Tampilkan kotak skeleton dengan dimensi yang sama.

---

## ✅ Pengecualian: Spinner pada Tombol Aksi (`AppButton` + In-Flight Guard)

Spinner kecil **HANYA** diizinkan di dalam elemen tombol aksi saat request/mutasi pengguna (Submit, Simpan, Update, Hapus) sedang diproses oleh backend.

Untuk mencegah *double click* dan *double submission* secara deterministik:
1. **Wajib Gunakan Wrapper `AppButton` (`@/components`)**:
   - **Vue**: `<AppButton label="Simpan" loading-label="Menyimpan..." :loading="isSubmitting" @click="handleSave" />`
   - **React**: `<AppButton label="Simpan" loadingLabel="Menyimpan..." loading={isSubmitting} onClick={handleSave} />`
   - `AppButton` otomatis menggabungkan `disabled = Boolean(disabled || loading)`, menyetel `aria-busy` & `aria-disabled`, serta memblokir `@click`/`onClick` di JavaScript saat `loading` aktif (mengatasi bug `mergeProps` PrimeVue 4 ketika `:disabled="false"` menimpa status disabled bawaan `:loading="true"`).
2. **Wajib In-Flight Guard Sinkron pada Handler**:
   - Gunakan `useForm` untuk form (sudah melindungi `handleSubmit` terhadap tekan `Enter` berulang saat `isSubmitting` aktif).
   - Gunakan `useAsyncAction` (`@/composables` di Vue / `@/hooks` di React) untuk tombol aksi non-form agar *rapid double-click* dalam satu frame tetap ditolak sebelum DOM selesai re-render.
