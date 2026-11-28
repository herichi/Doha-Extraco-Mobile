# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Qatar Panel Tracker" / DohaExtraCo PT: tracks precast facade panels through production → delivery → installation → QC. Two front-ends share one Supabase backend (project `xpwvyqhkxucpqvncyprw`):

- **`mobile-app/`**: the Expo / React Native app (Expo SDK 54, RN 0.81, React 19). This is the main product in this repo. Android package `com.dohaextraco.pt`.
- **Repo root (`src/`, root `package.json`)**: the Create React App web admin dashboard (React 19, Tailwind, Radix/shadcn-style `src/components/ui`). It deploys to Vercel (`vercel.json`, output `build/`).

`node_modules` is not installed in either package. Run `npm install` in the package you work on.

### Root-level gotchas
- Several files in root `src/` now import React Native / Expo packages that the web app does not depend on: `src/contexts/AuthContext.tsx`, `src/contexts/ToastContext.tsx`, `src/components/ProtectedRoute.tsx` and `src/lib/supabase.ts`. Root `App.tsx`, `app.json` and `eas.json` are also stray Expo files whose imports point to `./src/screens/...`, which does not exist. Expect the web build to fail until these are reconciled. Check which app a file belongs to before editing it.
- `src/package.json` is a leftover Vite manifest. It is not used; the root `package.json` (react-scripts) is the real one.
- Root `tsconfig.json` `include` lists two `mobile-app` screen files by hand.
- The ~70 root-level `*.sql`, `debug_*.js`, `test_*.js` and `*_FIX.md` files are one-off Supabase migrations, diagnostics and write-ups. They are not a test suite. `database_schema.sql` is the base schema; the other SQL files are incremental patches applied by hand in the Supabase SQL editor (no migration tool).

## Commands

Mobile (`cd mobile-app`):
```bash
npm start                    # expo start (also: npm run android / ios / web)
npm run prebuild             # node pre-build-check.js (sanity checks before an EAS build)
npm run prebuild:play        # same, with Play Store checks
npm run build:android        # EAS preview profile → APK
npm run build:play           # EAS production profile → AAB (autoIncrement)
npm run submit:play          # EAS submit latest build to the Play internal track
npm run update:preview -- "msg"     # EAS OTA update (JS-only changes)
npm run update:production -- "msg"
npm run version:patch|minor|major   # scripts/version.js bumps app.json version + versionCode/buildNumber
```
The mobile app has no lint or test setup. Type-check with `npx tsc --noEmit`.

Web (repo root):
```bash
npm start            # CRA dev server
npm run build        # production build → build/
npm test             # react-scripts test (Jest, watch mode). Single test: npm test -- -t "name" or npm test -- src/App.test.tsx
```
The web app reads `REACT_APP_SUPABASE_URL` / `REACT_APP_SUPABASE_ANON_KEY` from `.env` (`src/lib/supabase.js`). The mobile app hardcodes the anon key in `mobile-app/src/lib/supabase.ts`.

See `mobile-app/BUILD_INSTRUCTIONS.md`, `BUILD_CHECKLIST.md` and `VERSIONING_GUIDE.md` for the full Play Store and OTA workflow. Use a full EAS build for native, plugin or `app.json` changes, and an OTA update for JS-only changes.

## Architecture

### Auth (custom, not Supabase Auth)
Both apps authenticate against the `public.users` table, not `supabase.auth`. `AuthContext.login` selects users (joined to `customers` via `users_customer_id_fkey`), matches username or email client-side, checks `status` for inactive accounts, and verifies `password_hash` with `bcryptjs` on the client. The user object minus `password_hash` is persisted to `expo-secure-store` (mobile) or local storage (web). RLS therefore works with the anon key, so access control is enforced in the app layer.

### RBAC and the panel status machine
These are the core business rules. They are duplicated, and have drifted, between `src/utils/` and `mobile-app/src/utils/`. When you change one, check the other.
- `rolePermissions.ts`: the `UserRole` union (Administrator, Data Entry, Production engineer, QC Factory, Store Site, QC Site, Foreman Site, Site Engineer, Customer) and per-resource CRUD and navigation permissions. The Customer role is limited to its own projects (`customerSpecific`).
- `statusValidation.ts`: `PANEL_STATUSES` (12 statuses; panels store the **numeric index**), `STATUS_FLOW` (allowed transitions by index), `SPECIAL_STATUSES` (On Hold / Cancelled / Broken at Site), and `ROLE_STATUS_RESTRICTIONS` (which statuses each role may set). Every status change goes through `validateStatusTransitionWithRole`.
- `panelStatusHistory.ts`: writes and reads the `panel_status_histories` audit trail. Status changes must also insert a history row.

### Data model
Hierarchy: customers → projects → buildings → facades → panels. Panel groups have a **many-to-many** relationship with panels (see `MANY_TO_MANY_MIGRATION_SUMMARY.md`). They are managed through the RPCs `create_panel_group_from_panels` and `add_panels_to_group`. Other tables: `notes` (scoped by `project_id`), `scan_history` (mobile QR scans), `users`. Delete cascades and triggers on panels and projects have been patched repeatedly (`fix_*cascade*.sql`, `fix_panel_delete_*.sql`). Check the live DB behavior before assuming a cascade exists.

### Mobile app flow (`mobile-app/App.tsx`)
Splash → **license gate** → Login → `Main` bottom tabs (Projects, PanelGroups, Notes, Profile, plus a custom `CustomTabBar`), with separate `Scanner` and `History` stacks. Each tab is its own stack, and `PanelDetails` is registered in several stacks. Route param types live in `src/types/navigation.ts`.
- License system (`src/lib/license.ts`, `LICENSE_SETUP.md`, root `create_app_licenses.sql`): first launch calls the RPC `activate_app_license(p_license_key, p_device_fingerprint, p_app_slug)`, and every launch calls `validate_app_license_activation`. The key is stored in SecureStore. The device fingerprint is the Android ID or iOS vendor ID combined with `applicationId`.
- QR scanner (`expo-camera`) resolves a panel and leads to `StatusUpdateScreen` / `StatusChangeDialog`, which can attach photos (`expo-image-picker`) and location (`expo-location`).
- UI helpers: `src/constants/colors.ts`, `src/utils/responsive.ts`, and the `LoadingOverlayContext` / `ToastContext` providers.

### Web app (`src/`)
React Router routes are in `src/App.tsx`, each wrapped in `ProtectedRoute` + `Layout`. `/users` uses `AdminRoute`, and `RoleBasedRedirect` handles `/`. `ProjectDetailsPage` composes the `components/project-details/*Section` components. Bulk import pages parse CSV/XLSX with the `xlsx` package; see `BULK_IMPORT_GUIDE.md` and `sample_projects_import.csv`.

## Secrets in the tree
`mobile-app/doha-extraco-*.json`, `mobile-app/credentials/` and `.env` contain real credentials. Never print their contents, copy them elsewhere, or commit them.
