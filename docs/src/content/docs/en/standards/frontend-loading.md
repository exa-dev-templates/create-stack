---
title: Frontend Loading State & Skeleton Loaders
description: Mandatory skeleton placeholders and strict prohibition of circular page spinners
---

This standard applies universally across all frontend templates (`template-react` and `template-vue`).

---

## 🚫 Strict Prohibition: Circular Loading Spinners

❌ **STRICTLY PROHIBITED** to use circular spinners for:
- Full-page loading states
- Data tables (`DataTable`)
- Card grids and item lists
- Profile or form detail views

**UX Justification**: Circular page spinners induce severe Cumulative Layout Shift (CLS) and deliver poor perceived responsiveness.

---

## ✅ Mandatory: Skeleton Loaders

Every asynchronous data state must render **Skeleton Loaders** mirroring the structural geometry of the pending content:
- For tables: Render rows of horizontal skeleton bars.
- For profile cards: Render circular skeletons for avatars and matching bars for metadata.
- For charts: Render placeholder skeleton containers matching final dimensions.

---

## ✅ The Action Button Exception (`AppButton` + In-Flight Guard)

A spinner is permitted **ONLY** inside an interactive action button while a user-triggered mutation (Submit, Save, Update, Delete) is actively in-flight.

To deterministically prevent duplicate clicks and double submissions:
1. **Use the `AppButton` Wrapper (`@/components`)**:
   - **Vue**: `<AppButton label="Save" loading-label="Saving..." :loading="isSubmitting" @click="handleSave" />`
   - **React**: `<AppButton label="Save" loadingLabel="Saving..." loading={isSubmitting} onClick={handleSave} />`
   - `AppButton` automatically combines `disabled = Boolean(disabled || loading)`, sets `aria-busy` & `aria-disabled`, and blocks `@click`/`onClick` in JavaScript while loading (preventing the PrimeVue 4 `mergeProps` bug where `:disabled="false"` overrides `:loading="true"`).
2. **Enforce a Synchronous In-Flight Handler Lock**:
   - Use `useForm` for forms (includes a built-in re-entrancy guard against repeated `Enter` submissions while in-flight).
   - Use `useAsyncAction` (`@/composables` in Vue / `@/hooks` in React) for non-form action buttons so rapid double-clicks within the same frame cannot fire concurrent requests.
