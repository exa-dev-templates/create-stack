# AGENTS.md — Global Monorepo Guidelines for AI Coding Agents

Dokumen ini dibaca otomatis oleh Antigravity, Claude Code, Cursor, opencode, dan AI assistant lainnya saat membuka repositori root `templates`.

Repositori ini adalah kumpulan template arsitektur standar untuk backend (Express, FastAPI, Go Fiber, Spring Boot, Rust Axum), frontend (React, Vue), dan worker services (Go, Java, Python, TypeScript, Rust).

---

## 1. Aturan Global (Wajib Dipatuhi Tanpa Pengecualian)

### A. Backend Logging Terpusat (Rules: `.agents/rules/logging.md`)
- **WAJIB** menggunakan modul logging yang telah disediakan template masing-masing (`logger.ts` di Express, `logger.py` di FastAPI, `pkg/logging` di Go, `@Slf4j` di Java, `pkg/logging` via `tracing` di Rust).
- ❌ **DILARANG KERAS** menggunakan raw print: `console.log`, `print()`, `fmt.Println`, `System.out.println`, atau `println!`/`eprintln!`.
- Semua log harus terstruktur (JSON), menyertakan konteks (`requestId`, metadata), serta level yang tepat (`DEBUG`, `INFO`, `WARN`, `ERROR`).
- Jangan pernah me-log data rahasia/kredensial (password, JWT token, PIN, kartu kredit).

### B. Standardisasi Error Handling & Semantic Codes (Rules: `.agents/rules/error-handling.md`)
- Semua backend return error harus menyertakan kode semantik eksplisit dari konstanta (contoh: `USER_NOT_FOUND`, `INVALID_CREDENTIALS`, `EMAIL_ALREADY_EXISTS`).
- Pesan error default di backend **WAJIB** berbahasa Inggris. Lokalisasi bahasa (i18n) ditangani oleh client-side.

### C. Database Transactions (Rules: `.agents/rules/database-transactions.md`)
- Operasi mutasi database wajib berada dalam transaksi.
- Pada Go: Wajib *pure parameter passing* (`tx *sqlx.Tx`). Dilarang menyimpan atau mengambil transaksi dari `context.Context`.
- Pada Rust: Wajib *pure parameter passing* (`&mut sqlx::Transaction<'_, sqlx::Postgres>` atau `&mut sqlx::Transaction<'_, sqlx::MySql>`). Dilarang menyembunyikan transaksi dalam task-local context.
- Pada Java: Wajib `@Transactional` untuk operasi mutasi dan `@Transactional(readOnly = true)` untuk operasi pembacaan.

### D. Frontend Loading State & Skeleton (Rules: `.agents/rules/frontend-loading.md` | Skill: `frontend-loading-skeleton`)
- **WAJIB SKELETON**: Setiap pemuatan data asinkron (fetch API, list, tabel `DataTable`, card grid, detail profil) wajib menampilkan **Skeleton loader**.
- ❌ **DILARANG LOADING MUTER**: Dilarang menggunakan circular spinner / spinner berputar untuk memuat konten halaman, tabel, atau list.
- ✅ **KECUALI BUTTON**: Spinner berputar HANYA diizinkan pada komponen **Button** saat tombol aksi (Submit, Simpan, Hapus) sedang memproses request. Wajib gunakan wrapper `AppButton` (`@/components`) + in-flight guard (`useForm` / `useAsyncAction`) agar tombol otomatis `disabled`, memblokir `@click`/`onClick` saat loading, dan mencegah double submission.

### E. Keamanan Dependensi & Larangan Dependensi Sembarangan (Rules: `.agents/rules/package-security.md`)
- ❌ **DILARANG SEMBARANGAN MENAMBAH DEPS**: Wajib prinsip **Native-First & Zero-Bloat**. Dilarang menginstal library luar untuk utilitas sepele yang bisa dibuat dengan < 30 baris kode standar bawaan bahasa/runtime (hindari micro-packages seperti `is-odd`, `left-pad`, serta bloatware seperti `moment.js` atau full `lodash`).
- ❌ **DILARANG KERAS** menambahkan/menginstal package atau dependensi yang memiliki celah keamanan (*Known Vulnerabilities / CVE* tingkat High atau Critical), berstatus *deprecated*, atau *unmaintained*.
- **EVALUASI 5 PILAR**: Wajib evaluasi kebutuhan (*Necessity*), ukuran (*Bundle/Binary Size*), kedalaman (*Transitive Depth*), pemeliharaan (*Maintenance*), dan lisensi (*Permissive License: MIT/Apache/BSD*) sebelum menginstal.
- **WAJIB AUDIT KEAMANAN**: Setiap penambahan paket baru wajib diverifikasi keamanannya (`npm audit`, `pip-audit`, `go mod verify`, `cargo verify-project`) dan memastikan preflight check (`npm run predev` / `make preflight`) tetap lolos 100%.
- Jika dependensi pihak ketiga menarik transitive vulnerability, wajib gunakan fitur override (`overrides` di `package.json`, `replace` di `go.mod`, `[patch]` di `Cargo.toml`).

### F. Standardisasi Import & Larangan Per-Function Import (Rules: `.agents/rules/import-standards.md`)
- **WAJIB TOP-LEVEL FIRST**: Semua deklarasi import **WAJIB** berada di baris paling atas file (*module top-level*). Dilarang menyisipkan inisialisasi variabel/eksekusi kode di sela-sela import.
- ❌ **DILARANG KERAS IN-FUNCTION IMPORT**: Dilarang meletakkan import di dalam fungsi/method (seperti `def func(): import x` pada Python). Wajib patuhi standar resmi ekosistem (PEP 8 untuk Python, `simple-import-sort` & `import type` untuk TypeScript, `goimports` untuk Go, `rustfmt` untuk Rust, larangan wildcard `.*` untuk Java).
- ❌ **DILARANG WILDCARD IMPORT**: Dilarang menggunakan wildcard (`from x import *`, `import java.util.*`). Semua simbol wajib diimpor secara eksplisit agar mudah di-trace.
- **IKUTI BEST PRACTICE RESMI**: Dilarang mengarang konvensi import sendiri (*jangan ngide*). Wajib ikuti pengelompokan baku yang telah ditentukan aturan (Standard Library -> Third Party -> Internal Application Modules).

### G. Standardisasi Dokumentasi API & OpenAPI 3.0 (Rules: `.agents/rules/api-documentation.md`)
- **WAJIB INTERACTIVE SWAGGER & OPENAPI 3.0**: Setiap service backend (`template-express`, `template-fastapi-async`, `template-golang`, `template-java`, `template-rust`) **WAJIB** menyajikan dokumentasi interaktif di `/docs` (atau `/swagger-ui.html` di Java) dan skema raw di `/docs/openapi.json` (atau `/v3/api-docs` / `/openapi.json`).
- ❌ **DILARANG ENDPOINT TANPA DOKUMENTASI**: Dilarang menambahkan modul atau endpoint API baru tanpa mendaftarkannya ke dalam skema OpenAPI (tags, summary, request body schema, auth requirements, dan standard response `ApiResponse<T>`).
- Dokumentasi wajib selalu sinkron dengan kode aktual backend untuk mencegah *documentation drift*.

### H. Request Context & Correlation ID Propagation (Rules: `.agents/rules/logging.md`)
- **WAJIB PROPAGASI X-REQUEST-ID**: Setiap request yang masuk wajib diekstrak header `X-Request-ID`-nya (atau dibuatkan UUID unik baru), dikirim balik pada response headers, disertakan pada envelope JSON `BaseResponse.requestId`, serta disimpan dalam context store asynchronous thread-safe (`AsyncLocalStorage` di Node, `contextvars` di Python, `context.Context` di Go, `MDC` di Java, `tower_http::request_id` di Rust).
- **KORELASI DISTRIBUSI & LOGGING**: Semua log terstruktur NDJSON dan trace OpenTelemetry wajib memuat `requestId` (beserta `traceId` & `spanId` saat tracing aktif) untuk korelasi end-to-end tanpa perlu mengoper parameter logger secara manual.

### I. Unified Object Storage Driver (Rules: `.agents/rules/storage.md`)
- **WAJIB ABSTRAKSI PENYIMPANAN**: Setiap service backend **WAJIB** mengekspos driver penyimpanan file seragam (`StorageService` / `StorageDriver`) tanpa vendor lock-in, mendukung `minio`, `s3`, dan `local` via `STORAGE_PROVIDER`.
- **PRE-SIGNED URLS & KEAMANAN**: Wajib menyediakan method presigned upload/download URLs untuk efisiensi bandwidth server, serta memvalidasi canonical path pada driver `local` untuk mencegah celah Directory Traversal (`../`).
- **PENGUJIAN TESTCONTAINERS**: Setiap backend menyertakan suite integration test (`storage.test`) berbasis Testcontainers MinIO untuk verifikasi siklus upload/download/delete secara terisolasi.

### J. Frontend UI Components — PrimeUI-First (Rules: `.agents/rules/frontend-ui-components.md`)
- **WAJIB PRIMEVUE / PRIMEREACT**: Setiap pembuatan UI di `template-vue` dan `template-react` **WAJIB** menggunakan komponen resmi dari **PrimeVue 4** / **PrimeReact 10** (`InputText`, `Checkbox`, `Select`/`Dropdown`, `DatePicker`/`Calendar`, `DataTable`, `Dialog`, `ConfirmDialog`, `Card`, `Message`, `Tag`, `Avatar`, `Skeleton`, `Tabs`, `Menu`, dll.) serta `AppButton` (`@/components`) untuk tombol aksi.
- ❌ **DILARANG BIKIN KOMPONEN UI SENDIRI**: Dilarang membuat ulang kontrol UI dari raw HTML + Tailwind (seperti `<input type="checkbox">`, `<select>`, modal custom, dropdown custom, tabel mentah, atau alert custom) jika komponen Prime sudah tersedia. Gunakan Tailwind CSS v4 untuk layout, grid, spacing, tipografi, dan override visual di atas komponen Prime.

---

## 2. Struktur Template & Lokasi Modul

- `template-express/`: Express REST API (TypeScript, Clean Architecture, Zod, Winston)
- `template-fastapi-async/`: FastAPI Async (Python 3.10+, SQLAlchemy, Pydantic, JSON Logging)
- `template-golang/`: Go Fiber (Clean Architecture, sqlx, slog)
- `template-java/`: Spring Boot 4 / Java 17 (REST, Liquibase, SLF4J/Logback)
- `template-rust/`: Rust Axum (Clean Architecture, SQLx, Tracing, JWT)
- `template-react/`: React 19 + Vite (Tailwind CSS v4, PrimeReact Aura, Zustand)
- `template-vue/`: Vue 3 + Vite (Tailwind CSS v4, PrimeVue Aura, Pinia)
- `template-worker-*/`: Dedicated background worker services (Go, Java, Python, TypeScript, Rust)

Setiap subfolder template memiliki file `AGENTS.md` dan `.agents/skills/` mandiri saat dibuka sebagai workspace tersendiri.

