---
description: Mandatory PrimeUI-First component policy for frontend (PrimeVue for Vue, PrimeReact for React) instead of hand-rolling custom HTML/Tailwind UI primitives
trigger: glob
globs: "**/*.{tsx,vue,jsx,ts,js}"
---

# Frontend UI Components Rules (PrimeUI-First)

Semua kode frontend (`template-vue` dan `template-react`) **WAJIB** mengikuti prinsip **PrimeUI-First**: gunakan komponen resmi dari **PrimeVue 4** (di Vue) atau **PrimeReact 10** (di React) terlebih dahulu sebelum membuat komponen UI sendiri dari elemen HTML mentah + Tailwind.

---

## 1. WAJIB Gunakan Komponen PrimeVue / PrimeReact

Jika PrimeVue atau PrimeReact sudah menyediakan komponennya, **WAJIB** pakai komponen tersebut — **JANGAN** membuat ulang komponen UI dari nol dengan `<input>`, `<select>`, `<textarea>`, `<table>`, modal overlay custom, dropdown custom, atau tab custom:

| Kebutuhan UI | PrimeVue 4 (`template-vue`) | PrimeReact 10 (`template-react`) |
| :--- | :--- | :--- |
| **Action Button** | `AppButton` (`@/components`, wrapper `primevue/button`) | `AppButton` (`@/components`, wrapper `primereact/button`) |
| **Text / Search Input** | `InputText`, `IconField` + `InputIcon`, `Textarea`, `InputNumber` | `InputText`, `IconField` + `InputIcon`, `InputTextarea`, `InputNumber` |
| **Password** | `PasswordInput` (`@/components`) / `Password` | `PasswordInput` (`@/components`) / `Password` |
| **Checkbox / Radio / Switch** | `Checkbox` (`binary`), `RadioButton`, `ToggleSwitch` | `Checkbox`, `RadioButton`, `InputSwitch` |
| **Select / MultiSelect / Date** | `Select`, `MultiSelect`, `AutoComplete`, `DatePicker` | `Dropdown`, `MultiSelect`, `AutoComplete`, `Calendar` |
| **Table / List / Pagination** | `DataTable`, `Column`, `Paginator` | `DataTable`, `Column`, `Paginator` |
| **Modal / Drawer / Popover** | `Dialog`, `ConfirmDialog`, `Drawer`, `Popover`, `Tooltip` | `Dialog`, `ConfirmDialog`, `Sidebar`, `OverlayPanel`, `Tooltip` |
| **Feedback & Status** | `Toast`, `Message`, `Tag`, `Badge`, `Skeleton`, `ProgressBar` | `Toast`, `Message`, `Tag`, `Badge`, `Skeleton`, `ProgressBar` |
| **Navigation & Containers** | `Card`, `Tabs`, `Accordion`, `Menu`, `Breadcrumb`, `Avatar`, `Divider` | `Card`, `TabView`, `Accordion`, `Menu`, `BreadCrumb`, `Avatar`, `Divider` |

---

## 2. Peran Tailwind CSS v4 (Layout & Styling, Bukan Pengganti UI Kit)

- ✅ **Gunakan Tailwind CSS v4** untuk:
  - Tata letak (*layout*, `flex`, `grid`, `gap`, `space-y-*`, container, responsive breakpoints).
  - Tipografi, spacing, border halus, shadow, dan override warna/dimensi pada komponen Prime (berkat urutan `@layer properties, theme, base, primevue/primereact, components, utilities`).
- ❌ **DILARANG** membuat ulang primitif UI (custom checkbox, custom select dropdown, custom modal backdrop, custom data table, custom toast/alert) secara manual menggunakan `<div>`/`<input>` + Tailwind ketika komponen Prime sudah tersedia.

---

## 3. Kapan Wrapper Tipis Diperbolehkan?

Membuat wrapper tipis di `src/components/` diperbolehkan **HANYA** jika membungkus komponen PrimeVue/PrimeReact (bukan menggantikannya) untuk kebutuhan lintas-modul:
- **Safety / Bugfix Guard**: `AppButton` membungkus `primevue/button` / `primereact/button` agar `disabled || loading` + `@click`/`onClick` guard selalu aman.
- **Standardisasi Form & Aksesibilitas**: `FormField` (label + hint + error WCAG), `PasswordInput` (membungkus Prime `InputText`), dan `FormAlertBanner` (membungkus Prime `Message`).
- **Domain Component**: komponen komposit di `src/modules/<domain>/components/` yang menyusun beberapa komponen Prime (misal: `CreateUserDialog` menyusun `Dialog`, `InputText`, `Select`/`Dropdown`, `AppButton`).
